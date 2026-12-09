<div align="center">

[English](README.md) · **中文**

# Jingyu Lei

**南京大学 硕士在读 · 大模型 Agent × 运筹优化**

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

我关注的是**智能决策（Decision Intelligence）**：先预测会发生什么，再在真实约束下选出行动，最后让 Agent 把这条链路跑起来并自我校验。三层是协作关系：Agent 调用预测模型和求解器，而不是取代它们。同一套结构也能迁移到定价、库存、流量分配与资源调度等问题。

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 30, "rankSpacing": 36, "wrappingWidth": 400}}}%%
flowchart TB
    subgraph LOOP [" "]
        direction LR
        IN(["<b>复杂业务问题</b><br/>数据 · 目标 · 约束"]):::io
        subgraph H ["<b>③ 编排 · Agent Harness</b>　调用工具 · 分析 · 实验 · 受控执行"]
            direction LR
            P["<b>① 预测</b><br/>机器学习 · 深度学习"]:::p
            D["<b>② 决策</b><br/>运筹优化 · 不确定优化"]:::o
            P --> D
        end
        OUT(["<b>可执行方案</b><br/>+ 可核对证据"]):::io
        IN --> H --> OUT
    end
    T["<b>④ 训练</b><br/>微调 · 自进化 · 强化学习"]:::t
    LOOP <-. "轨迹 · 偏好 · 奖励信号进<br/>更好的模型出" .-> T

    classDef io fill:#F8FAFC,stroke:#64748B,stroke-width:1.5px,color:#0F172A
    classDef p fill:#DBEAFE,stroke:#2563EB,stroke-width:1.5px,color:#1E3A8A
    classDef o fill:#CCFBF1,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
    classDef t fill:#EDE9FE,stroke:#7C3AED,stroke-width:1.5px,color:#4C1D95
    style H fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style LOOP fill:#F8FAFC00,stroke:#CBD5E1,stroke-width:1px,stroke-dasharray:4 3
```

**能力 → 项目**

| 层 | 我能做什么 | 在哪里体现 |
| --- | --- | --- |
| **① 预测** | 特征体系、样本构造与预测模型离线训练（DeepFM 及经典机器学习） | **蚂蚁 × 南大**：由机器学习模型读取问题特征，为每个问题选出最合适的解法 |
| **② 决策** | 把语言描述的问题建成优化模型；整数规划；不确定优化（SAA / RO / DRO） | **蚂蚁 × 南大**：用 Multi-Agent 工作流对不确定优化问题自动建模，并基于物流、金融等真实场景构建基准 |
| **③ 编排** | Agent Harness：Tool Calling、本体限定动作、守卫规则、Trace 评测、LLM-as-Judge；自动化研究工作流 | **OntoCare**：服务与决策两套本体限定 Agent 能检索、能说、能做什么（检索命中率 62% → 89%）· **LitReview Agent**：检索 → 筛选 → 抽取证据 → 带引用的初稿，每一步留痕 |
| **④ 训练** | 基于 DeepSpeed ZeRO-3 的 LoRA / QLoRA 微调；harness 层自进化；下一步探索面向 Agent 决策的强化学习 | **OntoCare**：“评测-归因-优化”闭环自动改写 Prompt、检索参数与守卫规则（越界拦截率 21% → 72%） |

### 教育

- `2025 – 至今` **南京大学**  学术硕士
- `2021 – 2025` **中央民族大学**  本科 · GPA 4.57/5.0，专业排名 1/103 · 两次国家奖学金

### 项目与实践

| | 我做了什么 | 与 AI 的关系 | 链接 |
| --- | --- | --- | --- |
| 🏆 **OntoCare**<br><sub>Anker 黑客松冠军 · 2026.11</sub> | 团队项目，负责跨境售后客服 Agent 的 Agentic 检索链路与“评测-归因-优化”闭环。离线评测：检索命中率 62% → 89%，越界拦截率 21% → 72%。 | 大模型改写多语种客诉、精排证据；服务与决策两套本体限定它能说什么、做什么；闭环自动改写 Prompt、检索参数与守卫规则。 | [项目介绍](https://dddiu030jy.github.io/anker-OntoCare/) · [源码](https://github.com/dddiu030jy/anker-OntoCare) |
| 📚 **LitReview Agent**<br><sub>个人项目</sub> | 输入研究主题，输出有来源、可复核的文献综述初稿：多源检索、筛选、证据抽取、BibTeX 与审计记录。 | 大模型筛选论文、抽取证据并撰写带引用的初稿；每一步都留有记录，便于人工核对。 | [源码](https://github.com/dddiu030jy/literature-review-agent) |
| 💬 **字间 BetweenLines**<br><sub>个人项目 · 2026.11</sub> | 把导出的聊天记录变成 11 张统计图和一份论文格式的报告，全程在本机浏览器里处理，21 万条消息约 6 秒跑完。 | 借助 AI 编程 Agent（Claude Code）从零完成；文本部分用到分词、两人专属词的对数几率比对比、逐月用词相似度等 NLP 方法；下一阶段计划接入端侧大模型做对话复盘。 | 私有仓库，正在开发中 |

<sub>**技术栈** · Python · PyTorch · LangGraph · LangChain · RAG · Tool Calling · LoRA / QLoRA · DeepSpeed · DeepFM · 整数规划 · SAA / RO / DRO · 更新于 2026 年 12 月</sub>
