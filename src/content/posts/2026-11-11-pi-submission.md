---
title: pi-durable submissions 请求提交接纳控制层
pubDatetime: 2026-11-02T14:23:00Z
description: 关于 pi durbale 的 Submissions 层所需要了解的一切
tags:
  - 随便写写
featured: false
draft: false
---
> pi/packages/durable/src/harness/submissions.ts

submissions 在 pi-durable 中的定位是一个用于控制请求的接纳层，它约束了发送给大模型的请求何时何种情况被正式发送，何时何种情况需要被排队等待或是被拒绝。它抽象解决了 harness 运行时在长推理、异步重试与上下文边界下的核心控制问题。

控制接纳层的入口是一个SubmissionDraft请求，根据类型条目和忙碌时等的处理方式不同设定三种不同的进入控制层的请求类型，分别是用户输入请求、业务输入请求和续跑请求。

submissions 对于一个到来的草稿请求(SubmissionDraft)，经过控制接纳层，会产生三种不同类型的状态，分别是 "done", 代表任务已经已经被最终落盘；"queue" 代表这个请求被暂时在队列中进行挂起，这个队列在 pi-durable 中被称为收件箱，下文统一用收件箱来称呼此队列; "placed" 请求成功消费，这次请求所附带的内容已经被装载到了上下文当中，并启动agent开始落盘。

![](../posts/_releases/assets/pi-submission/concept-overall.png)

对于一个 SubmissionDraft 请求，在harness处于busy时存在两种queueModes，分别是 steer 和 follow。前者会在当前忙碌请求接收后在下一次调度发生前将收件箱中的所有内容一同带入上下文，后者要等待整个 turn 结束后才会做出前者的动作，目前绝大部分现代harness都已经使用了 steer 模式作为默认的 busy 请求处理策略。

![](../posts/_releases/assets//pi-submission/steervsfollowup.png)

同样的，对于一个 pi-durbale 请求草稿，本身有三种请求类型，"userInput"、"write"、"continue", 其中 userInput 代表用户的输入内容，具有明确的 busy 和 idle 时处理策略；"write" 用于写入下游业务信息或纯UI展示；continue 在现有上下文上启动运行，不添加用户消息。仅适用于空闲会话；忙碌时抛出异常，不会走收件箱排队。

### 从一个请求开始

对于任何一个请求，附带四种必要参数，当前sessions操纵权，用于提交事务信息、待写入的草稿信息、queueModes模式和当前会话id。首先，若此次请求的草稿中的请求id在session中已经存在了，而且草稿条目类型和已经存在的草稿条目类型一致，那么就直接获取此条目的落盘缓存，并直接把此请求落盘为 "done" 状态
但如果请求 id 已经存在、草稿类型却和历史记录对不上，说明出现了同 id 不同语义的冲突，这里会直接抛出异常拒绝。
确认这是一个全新的请求后，接纳层不会马上急着去查模型忙不忙，而是先判断它能不能走快速通道：如果这次请求是 write 类型，且内容只是纯 UI 展示，同时收件箱里也没有正在排队的会话重置操作，那么这条写入根本不干扰模型推理，直接追加进历史记录，并以 "done" 状态完成落盘即可。之所以还要额外确认收件箱里没有排队的重置，是为了避免这条展示条目落进即将被重置截断的旧上下文里。
走不到快速通道的请求，接下来就要读取 LiveDoc 来判断当前会话到底处于忙碌（busy）还是空闲（idle）状态了。在正式分流前，这里还会顺手完成两步前置校验：如果会话正忙且进来的是采用 steer 策略的用户输入，会先把当前正在跑的任务的追踪信息关联到本次请求的链路中，方便后续在收件箱消费时串起上下文；另一方面，严格执行调用方声明的拒收策略，忙碌时收到 whenBusy: "reject" 的用户输入直接抛出 ConversationBusy，空闲时收到 whenIdle: "reject" 的用户输入则直接抛出 ConversationIdle。

通过前置校验后，请求会按照类型和当前会话状态正式进入三条分流路径：
第一条路径专门处理 continue 类型。就像前面提到的，continue 从不走收件箱排队，如果此时会话正忙，在产生任何写入之前就会直接抛出 ConversationBusy。只有在会话空闲时，它才会先准备边界（prepareBoundary）并创建一条状态为 "placed" 的提交记录，接着调用 applyBoundary 以 final 模式把收件箱里可能遗留的排队项（比如上一次运行失败后保留下来的项）先结算进历史，再把这些项连同自己一起交给 startRun 启动新一轮运行，最终返回 "placed"。

第二条路径覆盖会话正在忙碌或者会话虽然空闲，但收件箱里还有积压条目这两种情况。只要满足其一，为了保证严格的先后顺序，新请求都会先在数据库里记下一条状态为 "queued" 的提交记录，并按 write、steer 或 followUp 的模式塞进收件箱队尾。入队之后再按忙闲分叉：如果会话确实正忙，不需要在此时结算收件箱，直接返回 "queued" 等待后续边界调度即可；如果会话其实是空闲的，只是被收件箱里的积压挡住了，就会立刻执行一次 final 模式的 applyBoundary 结算收件箱，并把选出来的用户输入通过 startRun 触发运行。结算完成后，write 请求已经随边界写入历史，状态直接落为 "done"；而用户输入则要看当前的 queueModes 有没有把它一并打包进本次运行，成功带进去了就是 "placed"，没轮到它则继续留在收件箱里保持 "queued"。

第三条路径是最干净的直通场景，也就是会话空闲且收件箱为空。此时不需要再去收件箱绕一圈：如果是 write 请求，先通过 isStale 检查它想修改的 head 位置是不是已经落后于当前会话的活跃起点（典型场景就是后台上下文压缩刚算完，但会话在这期间已经被重置到了更新的位置），一旦判定过期，就不往聊天记录里写，而是直接生成一条 unanswered（原因为 stale）的提交单并以 "done" 返回；没过期则正常追加条目并落盘为 "done"。如果是用户输入，就直接把消息追加进会话上下文，记录为 "placed" 状态并调用 startRun 拉起 agent 开始运行，整条接纳流程到此闭环。

![](../posts/_releases/assets/pi-submission/flow.png)