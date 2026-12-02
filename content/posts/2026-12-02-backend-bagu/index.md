---
title: "2026-12-02 后端架构八股学习笔记：跟着一个请求走一遍"
date: 2026-12-02
draft: false
tags: ["后端", "系统设计", "八股", "面试", "学习笔记"]
math: false
ShowToc: true
TocOpen: true
cover:
  image: "cover.png"
  alt: "一个请求从客户端经过负载均衡、网关、业务服务，到 Redis、MySQL 和消息队列的架构图 / A request flowing from the client through the load balancer, gateway and service to Redis, MySQL and a message queue"
description: "把后端八股做成一个可交互的动画网站：全景架构图上跟着一个请求走，七章模拟器（缓存三大事故、一致性哈希、限流、B+ 树与隔离级别、消息不丢、CAP、熔断），再对照 Amazon、Google、Meta、Microsoft、TikTok、Netflix、Snowflake 的公开技术栈。中英双语。"
---

这篇是我准备后端面试时整理的八股笔记。与其背一堆名词，不如跟着一个请求走一遍：从 DNS 到负载均衡、网关、业务服务，再到缓存、数据库和消息队列，每一站都问三个问题：它是什么、为什么需要它、拿掉会怎样。

This is my note on backend fundamentals ("八股") while preparing for backend interviews. Instead of memorizing terms, I follow one request end to end: DNS, load balancer, gateway, service, then cache, database and message queue. At each stop I ask three questions: what it is, why we need it, and what breaks without it.

**[全屏打开交互版 / Open the full interactive page](/backend-bagu/)**

<iframe src="/backend-bagu/" title="后端架构八股图解 / Backend architecture fundamentals" loading="lazy" style="width:100%;height:860px;border:1px solid #d8dbe4;border-radius:12px"></iframe>

## 里面有什么 / What's inside

- **全景图**：5 个场景（缓存命中、未命中、下单写入、被限流、CDN），圆点沿路径流动，点任意节点看它的八股卡片。
- **Overview map**: five scenarios (cache hit, cache miss, placing an order, rate-limited, CDN). A token travels the path; click any node for its card.
- **缓存**：穿透、击穿、雪崩模拟器，开关防护看数据库 QPS；四种缓存更新策略的并发交错逐步演示。
- **Cache**: a penetration / stampede / avalanche simulator with protections you can toggle, plus a step-by-step race between four cache-update strategies.
- **负载均衡**：一致性哈希环，加减节点看迁移比例，对比取模哈希和虚拟节点。
- **Load balancing**: a consistent-hashing ring that shows how many keys move when nodes join or leave, against modulo hashing and virtual nodes.
- **限流**：令牌桶、漏桶、固定窗口、滑动窗口实时运行。
- **Rate limiting**: token bucket, leaky bucket, fixed window and sliding window running live.
- **MySQL**：B+ 树查找与范围查询，四种隔离级别下两个事务的读结果，MVCC。
- **MySQL**: B+ tree point and range lookups, what two transactions see under each isolation level, and MVCC.
- **消息队列**：消息会在三处丢失，逐个打开防护，再用幂等挡住重复。
- **Message queues**: three places a message can be lost, the fix for each, and idempotency to absorb duplicates.
- **分布式**：三节点 CAP 演示、Redis 分布式锁、分布式事务对比、雪花 ID。
- **Distributed systems**: a three-node CAP demo, Redis locks, distributed transactions compared, Snowflake IDs.
- **高可用**：拖动错误率，看熔断器在关闭、打开、半开之间切换。
- **High availability**: drag the error rate and watch a circuit breaker move between closed, open and half-open.
- **美国大厂**：同一套八股在 Amazon、Google、Meta、Microsoft、TikTok、Netflix、Snowflake 分别用什么组件；系统设计高频题对应哪一章；面试时的英文说法。
- **US big tech**: which components Amazon, Google, Meta, Microsoft, TikTok, Netflix and Snowflake use for each layer, which system design questions map to which chapter, and how to say each concept in English.

## 一点体会 / Takeaway

八股不是用来背的。美国面试很少直接问「缓存击穿是什么」，而是在系统设计里追问「热点 key 过期了会怎样」。把每个知识点准备成一段 30 秒的回答：问题、选项、代价、我的选择，就够用了。

These fundamentals aren't for reciting. US interviews rarely ask "what is a cache stampede" directly; they ask "what happens when this hot key expires?" during system design. A 30-second answer per concept, covering the problem, the options, the trade-offs and my pick, is enough.

> 模拟器里的流量和概率是示意模型；哈希环、限流、熔断、B+ 树查找是真实运行的算法。大厂技术栈来自公开论文、技术博客和开源项目。
>
> Traffic and probabilities in the simulators are illustrative; the hash ring, rate limiters, circuit breaker and B+ tree lookup are real running code. Company stacks come from public papers, engineering blogs and open-source projects.
