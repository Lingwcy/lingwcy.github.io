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

submissions 在 pi-durable 中的定位是一个用于控制请求的接纳层，它约束了发送给大模型的请求何时何种情况被正式发送，何时何种情况需要被排队等待或是被拒绝。它抽象并解决了 harness 运行时在长推理、异步重试与上下文边界下的核心控制问题。

submissions 对于一个到来的请求，会产生三种不同类型的状态，分别是 "done", 代表任务已经已经被最终落盘；"queue" 代表这个请求被暂时在队列中进行挂起，这个队列在 pi-durable 中被称为收件箱，下文统一用收件箱来称呼此队列; "placed" 请求成功消费，这次请求所附带的内容已经被装载到了上下文当中，并启动agent开始落盘。

对于一个 pi-durable 请求，在harness处于busy时存在两种queueModes，分别是 steer 和 follow。前者会在当前忙碌请求接收后在下一次调度发生前将收件箱中的所有内容一同带入上下文，后者要等待整个 turn 结束后才会做出前者的动作，目前绝大部分现代harness都已经使用了 steer 模式作为默认的 busy 请求处理策略。

同样的，对于一个 pi-durbale 请求草稿，本身有三种请求类型，"userInput"、"write"、"continue", 其中 userInput 代表用户的输入内容，具有明确的 busy 和 idle 时处理策略；"write" 用于写入下游业务信息或纯UI展示；continue 在现有上下文上启动运行，不添加用户消息。仅适用于空闲会话；忙碌时抛出异常，不会走收件箱排队。

### 从一个请求开始

对于任何一个请求，附带四种必要参数，当前sessions操纵权，用于提交事务信息、待写入的草稿信息、queueModes模式和当前会话id。首先，若此次请求的草稿中的请求id在session中已经存在了，而且草稿条目类型和已经存在的草稿条目类型一致，那么就直接获取此条目的落盘缓存，并直接把此请求落盘为 "done" 状态


flowchart TB
    subgraph S1["一、请求接入与幂等防护 (Ingress & Idempotency)"]
        ClientReq["客户端提交请求<br/>Submission Draft"] --> IdempGuard{"幂等指纹校验<br/>requestId Check"}
        IdempGuard -->|已存在相同请求| IdempHit["命中幂等缓存<br/>直接返回历史提交单"]
        IdempGuard -->|类型冲突| RejectConflict["抛出类型冲突异常<br/>Error: Request conflict"]
        IdempGuard -->|新请求或无Id| FastPathCheck{"仅展示写入判定<br/>isDisplayOnly Check"}
    end

    subgraph S2["二、快速通道与接纳仲裁 (Gatekeeper & Arbiter)"]
        FastPathCheck -->|是展示写入且无排队重置| DirectWriteCommit["绕过AI调度引擎<br/>写入条目并结算为 done"]
        FastPathCheck -->|常规业务提交| SessionCheck["会话状态机嗅探<br/>LiveDoc: Busy vs Idle"]

        SessionCheck --> PolicyCheck{"忙闲策略仲裁<br/>whenBusy / whenIdle"}
        PolicyCheck -->|命中拒绝策略| PolicyReject["快速失败拦截<br/>抛出 ConversationBusy / Idle"]
        PolicyCheck -->|Continue恢复原语| RecoveryCheck{"会话状态校验<br/>必须为空闲状态"}
        PolicyCheck -->|策略允许| FlowDispatch{"分流调度<br/>会话是否忙碌 或 收件箱有积压?"}
    end

    subgraph S3["三、收件箱缓冲与遥测注入 (Inbox & Telemetry)"]
        FlowDispatch -->|忙碌或收件箱非空| InboxEnqueue["收件箱缓冲入队<br/>Inbox Items Push"]
        PolicyCheck -.->|whenBusy 为 steer| SteerTrace["遥测链路动态注入<br/>Trace Link: 关联正在运行的任务"]
        SteerTrace -.-> InboxEnqueue
        
        InboxEnqueue --> DrainCheck{"会话处于空闲状态?"}
        DrainCheck -->|是 空闲已消化| BoundaryDrain["结算上下文最终边界<br/>吸收排队条目拉起运行"]
        DrainCheck -->|否 仍在忙碌| StateQueued
    end

    subgraph S4["四、边界验证与直接执行 (Boundary & Direct Run)"]
        FlowDispatch -->|空闲且无积压| DirectType{"提交类型判断"}
        
        DirectType -->|write 操作| StaleCheck{"上下文边界版本校验<br/>isStale: Head是否已过期"}
        StaleCheck -->|已过期| StaleCommit["安全保护: 放弃历史追加<br/>标记 status: unanswered"]
        StaleCheck -->|有效| NormalWriteCommit["直接追加至会话历史<br/>结算 status: done"]

        DirectType -->|input 操作| DirectRun["装载输入至模型上下文视窗<br/>创建 status: placed 记录"]
        DirectRun --> StartRunEngine["拉起模型推理任务<br/>startRun 启动新会话"]

        RecoveryCheck -->|忙碌中| RejectBusy["破坏不排队原则<br/>抛出 ConversationBusy"]
        RecoveryCheck -->|空闲| ResumeRun["吞并上一轮失败残留项<br/>吸收历史无缝断点续接"]
        ResumeRun --> StartRunEngine
        BoundaryDrain --> StartRunEngine
    end

    subgraph S5["五、提交生命周期终态流转 (Lifecycle Sink)"]
        IdempHit --> StateDone["提交状态: done<br/>(已落盘 / 幂等响应 / 纯展示)"]
        DirectWriteCommit --> StateDone
        NormalWriteCommit --> StateDone
        StaleCommit --> StateDone

        StateQueued["提交状态: queued<br/>(挂起缓冲 / 等待下一轮调度)"]

        StartRunEngine --> StatePlaced["提交状态: placed<br/>(已装载进上下文 / Run运行中)"]
    end