<div align="center">

[English](README.md) · **中文**

# 雷景喻 · Jingyu Lei

**南京大学 管理科学与工程 硕士在读 · 大模型 Agent × 运筹优化**

*从语言到决策：* 我做的大模型 Agent，把一个业务问题<br>
变成一个模型、一个决策，以及一份别人能核对的证据。

[![邮箱](https://img.shields.io/badge/%E9%82%AE%E7%AE%B1-dddiu030jy%40163.com-0A66C2?style=flat-square&logo=maildotru&logoColor=white)](mailto:dddiu030jy@163.com)
![南京大学](https://img.shields.io/badge/%E5%8D%97%E4%BA%AC%E5%A4%A7%E5%AD%A6-%E7%AE%A1%E7%90%86%E7%A7%91%E5%AD%A6%E4%B8%8E%E5%B7%A5%E7%A8%8B-6A1B9A?style=flat-square)
![求实习](https://img.shields.io/badge/%E6%AD%A3%E5%9C%A8%E5%AF%BB%E6%89%BE-%E5%A4%A7%E6%A8%A1%E5%9E%8B_%2F_Agent_%E7%AE%97%E6%B3%95%E5%AE%9E%E4%B9%A0-2E7D32?style=flat-square)

</div>

---

### 近况

- `2026.11` 🏆 Anker 首届黑客松 · 智能服务赛道冠军，项目 *OntoCare*
- `2026.07` 加入滴滴国际化智能客服 AI，任算法实习生
- `2025.12` 参与蚂蚁集团 × 南京大学校企合作，做基于 Multi-Agent 的不确定优化问题自动化建模
- `求职中` 大模型 / Agent 算法实习

### 研究主线

> **大模型 Agent 做出的业务决策，能不能让人信得过？**

真实的决策都从语言开始——一张客诉工单、一个营销目标、一份排产需求——最后落到一个有代价的动作上。我的工作沿着这条路径从头做到尾，再把出错的地方反馈回模型。

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 30, "rankSpacing": 36, "wrappingWidth": 400}}}%%
flowchart TB
    subgraph LOOP [" "]
        direction LR
        IN(["语言描述的<br/>业务问题"]):::io
        F["<b>① 建模</b><br/>语言 → 可求解模型"]:::f
        D["<b>② 决策</b><br/>预测模型 · 求解器"]:::d
        V["<b>② 校验</b><br/>守卫规则 · 评审"]:::v
        OUT(["决策<br/>+ 证据"]):::io
        IN --> F --> D --> V --> OUT
    end
    T["<b>③ 训练</b><br/>微调 · 自进化 · 强化学习"]:::t
    LOOP <-. "失败案例进 · 更好的模型出" .-> T

    classDef io fill:#F8FAFC,stroke:#64748B,stroke-width:1.5px,color:#0F172A
    classDef f fill:#DBEAFE,stroke:#2563EB,stroke-width:1.5px,color:#1E3A8A
    classDef d fill:#CCFBF1,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
    classDef v fill:#FEF3C7,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef t fill:#EDE9FE,stroke:#7C3AED,stroke-width:1.5px,color:#4C1D95
    style LOOP fill:#F8FAFC00,stroke:#CBD5E1,stroke-width:1px,stroke-dasharray:4 3
```

1. **建模** — 把自然语言问题转成可求解的模型：面向运筹建模的 Multi-Agent 工作流，不确定优化（SAA / RO / DRO）基准，以及为每个问题选择合适的解法。
2. **决策与校验** — 让 Agent 调用预测模型与求解器，并在结果到达用户之前先自我校验：经 Tool Calling 调度推荐模型与整数规划，用本体限定可执行动作，配合守卫规则与 LLM-as-Judge。
3. **模型训练** — 用数据和反馈让模型与 Agent 变得更好：基于 DeepSpeed ZeRO-3 对大模型做 LoRA / QLoRA 微调，搭建 harness 层自进化闭环，下一步探索面向 Agent 决策的强化学习。

### 教育

- `2025 – 至今` **南京大学** · 管理科学与工程 学术硕士
- `2021 – 2025` **中央民族大学** · 应用统计学 本科 · GPA 4.57/5.0，专业排名 1/103 · 两次国家奖学金

### 项目与实践

| | 我做了什么 | 与 AI 的关系 | 链接 |
| --- | --- | --- | --- |
| 🏆 **OntoCare**<br><sub>Anker 黑客松冠军 · 2026.11</sub> | 团队项目，负责跨境售后客服 Agent 的 Agentic 检索链路与“评测-归因-优化”闭环。离线评测：检索命中率 62% → 89%，越界拦截率 21% → 72%。 | 大模型改写多语种客诉、精排证据；服务与决策两套本体限定它能说什么、做什么；闭环自动改写 Prompt、检索参数与守卫规则。 | [演示](https://web-production-195cd.up.railway.app/) · [源码](https://github.com/dddiu030jy/anker-OntoCare) |
| 📚 **LitReview Agent**<br><sub>个人项目</sub> | 输入研究主题，输出有来源、可复核的文献综述初稿：多源检索、筛选、证据抽取、BibTeX 与审计记录。 | 大模型筛选论文、抽取证据并撰写带引用的初稿；每一步都留有记录，便于人工核对。 | [源码](https://github.com/dddiu030jy/literature-review-agent) |
| 💬 **字间 BetweenLines**<br><sub>个人项目 · 2026.11</sub> | 把导出的聊天记录变成 11 张统计图和一份论文格式的报告，全程在本机浏览器里处理，21 万条消息约 6 秒跑完。 | 借助 AI 编程 Agent（Claude Code）从零完成；文本部分用到分词、两人专属词的对数几率比对比、逐月用词相似度等 NLP 方法；下一阶段计划接入端侧大模型做对话复盘。 | 私有仓库，正在开发中 |

<sub>**技术栈** · Python · PyTorch · LangGraph · LangChain · RAG · Tool Calling · LoRA / QLoRA · DeepSpeed · DeepFM · 整数规划 · SAA / RO / DRO · 更新于 2026 年 12 月</sub>
