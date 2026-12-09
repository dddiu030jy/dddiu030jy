<div align="center">

**English** · [中文](README.zh-CN.md)

# Jingyu Lei

**M.S. student @ Nanjing University · LLM Agents × Operations Research**

*From language to decisions:* I build LLM agents that turn a business problem<br>
into a model, a decision, and evidence that someone can check.

[![Email](https://img.shields.io/badge/Email-dddiu030jy%40163.com-0A66C2?style=flat-square&logo=maildotru&logoColor=white)](mailto:dddiu030jy@163.com)
![NJU](https://img.shields.io/badge/Nanjing_University-MSE-6A1B9A?style=flat-square)
![Open to internships](https://img.shields.io/badge/Open_to-LLM_%2F_Agent_internships-2E7D32?style=flat-square)

</div>

---

### Now · 近况

- `2026.11` 🏆 Champion, Intelligent Service Track, Anker inaugural hackathon, with *OntoCare*
- `2026.07` Joined DiDi International Customer Service AI as an algorithm intern
- `2025.12` Started an Ant Group × NJU collaboration on multi-agent modeling for uncertain optimization
- `looking` LLM / Agent algorithm internships

### Research line · 研究主线

> **Can an LLM agent make a business decision you can trust?**

My focus is **decision intelligence**: predict what will happen, choose an action under real constraints, and let an agent run that loop and check its own work. The layers cooperate: the agent calls the predictor and the solver instead of replacing them. The same structure carries over to pricing, inventory, traffic allocation and resource scheduling.

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 30, "rankSpacing": 36, "wrappingWidth": 400}}}%%
flowchart TB
    subgraph LOOP [" "]
        direction LR
        IN(["<b>Complex business problem</b><br/>data · goals · constraints"]):::io
        subgraph H ["<b>③ Orchestrate · Agent harness</b>　call tools · analyze · test · act within guardrails"]
            direction LR
            P["<b>① Predict</b><br/>machine learning · deep learning"]:::p
            D["<b>② Decide</b><br/>OR · uncertain optimization"]:::o
            P --> D
        end
        OUT(["<b>Actionable plan</b><br/>+ checkable evidence"]):::io
        IN --> H --> OUT
    end
    T["<b>④ Train</b><br/>fine-tuning · self-improvement · RL"]:::t
    LOOP <-. "traces, preferences,<br/>rewards in<br/>better models out" .-> T

    classDef io fill:#F8FAFC,stroke:#64748B,stroke-width:1.5px,color:#0F172A
    classDef p fill:#DBEAFE,stroke:#2563EB,stroke-width:1.5px,color:#1E3A8A
    classDef o fill:#CCFBF1,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
    classDef t fill:#EDE9FE,stroke:#7C3AED,stroke-width:1.5px,color:#4C1D95
    style H fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style LOOP fill:#F8FAFC00,stroke:#CBD5E1,stroke-width:1px,stroke-dasharray:4 3
```

**Where each layer shows up · 能力 → 项目**

| Layer | What I can do | Where it shows |
| --- | --- | --- |
| **① Predict** | Feature engineering, sample construction and offline training of predictive models (DeepFM, classical ML) | **Ant × NJU**: an ML model reads each problem's features and picks the solving method most likely to work |
| **② Decide** | Turn a problem described in words into an optimization model; integer programming; uncertain optimization (SAA / RO / DRO) | **Ant × NJU**: a multi-agent workflow that formulates uncertain-optimization problems, and a benchmark built from real logistics and finance cases |
| **③ Orchestrate** | Agent harness: tool calling, ontology-bounded actions, guardrails, trace-based evaluation, LLM-as-Judge; automated research workflows | **OntoCare**: two ontologies bound what the agent may retrieve, say and do (hit rate 62% → 89%) · **LitReview Agent**: search → screen → extract evidence → cited draft, every step logged |
| **④ Train** | LoRA / QLoRA fine-tuning with DeepSpeed ZeRO-3; harness-level self-improvement; RL for agent decisions as the next step | **OntoCare**: an evaluate → attribute → optimize loop rewrites prompts, retrieval settings and guardrails (out-of-scope interception 21% → 72%) |

### Education · 教育

- `2025 – now` **Nanjing University** · M.S.
- `2021 – 2025` **Minzu University of China** · B.S. · GPA 4.57/5.0, rank 1/103 · National Scholarship ×2

### Projects & practice · 项目与实践

| | What I did | How AI fits in | Links |
| --- | --- | --- | --- |
| 🏆 **OntoCare**<br><sub>Anker hackathon champion · 2026.11</sub> | Team project. Built the agentic retrieval and the evaluate → attribute → optimize loop for a cross-border after-sales agent. Offline: hit rate 62% → 89%, out-of-scope interception 21% → 72%. | The LLM rewrites multilingual complaints and reranks evidence; two ontologies bound what it may say and do; the loop rewrites its prompts, retrieval settings and guardrails. | [intro](https://dddiu030jy.github.io/anker-OntoCare/) · [code](https://github.com/dddiu030jy/anker-OntoCare) |
| 📚 **LitReview Agent**<br><sub>Side project</sub> | Topic in, sourced literature-review draft out: multi-source search, screening, evidence extraction, BibTeX, audit logs. | The LLM screens papers, extracts evidence and drafts a cited review; every step is logged so a person can check it. | [code](https://github.com/dddiu030jy/literature-review-agent) |
| 💬 **BetweenLines · 字间**<br><sub>Side project · 2026.11</sub> | Turns an exported chat log into 11 statistical charts and a paper-style report, entirely in the local browser; 210K messages in about 6 seconds. | Built end to end with an AI coding agent (Claude Code). The text side is NLP: word segmentation, log-odds keyword contrast between two speakers, monthly vocabulary similarity. An on-device LLM for conversation review is the planned next stage. | private repo, in development |

<sub>**Stack** · Python · PyTorch · LangGraph · LangChain · RAG · Tool Calling · LoRA / QLoRA · DeepSpeed · DeepFM · integer programming · SAA / RO / DRO · Updated Dec 2026</sub>
