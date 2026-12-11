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

![](../posts/_releases/assets/pi-submission/flow.png)