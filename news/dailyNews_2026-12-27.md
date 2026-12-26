---
title: "Daily News #2026-12-27"
date: "2026-12-27 03:16:30"
description: "ARTEX：AI 驱动的渗透测试工作流
kray：为 AI 代理优化的 Kubernetes CLI
Every Sign Counts：用于手语识别的视频数据集构建"
tags: 
- "Kubernetes"
- "数据集"
- "安全"

---

> - ARTEX：AI 驱动的渗透测试工作流
> - kray：为 AI 代理优化的 Kubernetes CLI
> - Every Sign Counts：用于手语识别的视频数据集构建

## 🤖 AI info

### [ARTEX：AI 驱动的渗透测试工作流](https://artex.lol/ai-penetration-testing)

来源：Hacker News - Newest: "AI"

发布时间：2026-12-27 01:47:13

文章介绍了 ARTEX，这是一套集成自主安全代理的渗透测试平台，适用于授权目标测试。AI 系统通过分析资产图谱和探索图谱，制定测试计划并执行非侵入性验证。与传统漏洞扫描器不同，ARTEX 强调基于上下文的动态决策，生成可重复的证据并支持问题修复后的验证。其优势在于自动化执行安全测试，同时保留人工审查高风险操作的能力。ARTEX 的工作流程包括资产映射、工具调用、结果记录和生成可信报告。该工具旨在与人工安全测试相辅相成，为定期攻击路径测试、API 安全验证等提供支持。

### [kray：为 AI 代理优化的 Kubernetes CLI](https://www.groundcover.com/blog/introducing-kray-a-k8s-cli-for-ai-agents)

来源：Hacker News - Newest: "AI"

发布时间：2026-12-27 02:57:25

本文介绍了开源工具 kray，这是一款针对 AI 代理的只读 Kubernetes CLI 和 MCP 服务器。相比 kubectl，kray 减少了 60% 的工具输出阅读量，并确保读取时不包括秘密信息。它通过只读访问和输出过滤，避免了潜在的危险操作，如误删重要工作负载。此外，通过实验，kray 展示了更高的效率和安全性，能在一次调用中定位问题根因，而不需要重复读取冗余数据。文章详细介绍了 kray 的功能、测试过程和基准结果，并鼓励开发者使用或参与改进。kray 的初衷是为 AI 代理减少误操作的风险，同时提升诊断 Kubernetes 集群问题的效率。

### [Every Sign Counts：用于手语识别的视频数据集构建](https://vrroom.github.io/everysigncounts/)

来源：Hacker News - Newest: "AI"

发布时间：2026-12-27 01:28:13

本文介绍了首个针对印度手语 (ISL) 的大规模数据集 ISL-5K 和相关基准 ISL-Spot 的构建方法。通过引入“人类-环中 (Human-in-the-Loop)”的机器学习策略，研究团队从字幕新闻视频中提取手语片段，并通过人工验证构建参考库。实验表明，新增的数据大幅提升了手语识别精度（+9.4 pp）。ISL-Spot 可用于手语识别、连续动作翻译和语义标注任务，并同时支持基于野外视频的测试集 ISL-Live。本项目旨在推动手语翻译与识别技术的发展，同时对外开放数据和合作机会。
