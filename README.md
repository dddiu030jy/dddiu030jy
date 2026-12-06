<div align="center">

**English** · [中文](README.zh-CN.md)

# Jingyu Lei · 雷景喻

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

Real decisions start as language — a support ticket, a marketing goal, a planning request — and end as an action with a cost. My work follows that path end to end, and feeds what goes wrong back into the model.

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 30, "rankSpacing": 36, "wrappingWidth": 400}}}%%
flowchart TB
    subgraph LOOP [" "]
        direction LR
        IN(["Problem<br/>in language"]):::io
        F["<b>① Formulate</b><br/>text → solvable model"]:::f
        D["<b>② Decide</b><br/>predictors · solvers"]:::d
        V["<b>② Verify</b><br/>guardrails · judge"]:::v
        OUT(["Decision<br/>+ evidence"]):::io
        IN --> F --> D --> V --> OUT
    end
    T["<b>③ Train</b><br/>fine-tuning · self-improvement · RL"]:::t
    LOOP <-. "failures in · better models out" .-> T

    classDef io fill:#F8FAFC,stroke:#64748B,stroke-width:1.5px,color:#0F172A
    classDef f fill:#DBEAFE,stroke:#2563EB,stroke-width:1.5px,color:#1E3A8A
    classDef d fill:#CCFBF1,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
    classDef v fill:#FEF3C7,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef t fill:#EDE9FE,stroke:#7C3AED,stroke-width:1.5px,color:#4C1D95
    style LOOP fill:#F8FAFC00,stroke:#CBD5E1,stroke-width:1px,stroke-dasharray:4 3
```

1. **Formulate · 建模** — Turn natural-language problems into solvable models: multi-agent workflows for optimization modeling, benchmarks for uncertain optimization (SAA / RO / DRO), and choosing the right method for each problem.
2. **Decide & verify · 决策与校验** — Let agents call predictive models and solvers, then check their own output before it reaches users: tool-calling over recommenders and integer programs, ontology-bounded actions, guardrails, LLM-as-Judge.
3. **Train · 模型训练** — Make models and agents better from data and feedback: LoRA / QLoRA fine-tuning of large models with DeepSpeed ZeRO-3, harness-level self-improvement loops, and reinforcement learning for agent decisions as the next step.

### Education · 教育

- `2025 – now` **Nanjing University** · M.S. Management Science & Engineering
- `2021 – 2025` **Minzu University of China** · B.S. Applied Statistics · GPA 4.57/5.0, rank 1/103 · National Scholarship ×2

### Projects & practice · 项目与实践

| | What I did | How AI fits in | Links |
| --- | --- | --- | --- |
| 🏆 **OntoCare**<br><sub>Anker hackathon champion · 2026.11</sub> | Team project. Built the agentic retrieval and the evaluate → attribute → optimize loop for a cross-border after-sales agent. Offline: hit rate 62% → 89%, out-of-scope interception 21% → 72%. | The LLM rewrites multilingual complaints and reranks evidence; two ontologies bound what it may say and do; the loop rewrites its prompts, retrieval settings and guardrails. | [demo](https://web-production-195cd.up.railway.app/) · [code](https://github.com/dddiu030jy/anker-OntoCare) |
| 📚 **LitReview Agent**<br><sub>Side project</sub> | Topic in, sourced literature-review draft out: multi-source search, screening, evidence extraction, BibTeX, audit logs. | The LLM screens papers, extracts evidence and drafts a cited review; every step is logged so a person can check it. | [code](https://github.com/dddiu030jy/literature-review-agent) |
| 💬 **BetweenLines · 字间**<br><sub>Side project · 2026.11</sub> | Turns an exported chat log into 11 statistical charts and a paper-style report, entirely in the local browser; 210K messages in about 6 seconds. | Built end to end with an AI coding agent (Claude Code). The text side is NLP: word segmentation, log-odds keyword contrast between two speakers, monthly vocabulary similarity. An on-device LLM for conversation review is the planned next stage. | private repo, in development |

<sub>**Stack** · Python · PyTorch · LangGraph · LangChain · RAG · Tool Calling · LoRA / QLoRA · DeepSpeed · DeepFM · integer programming · SAA / RO / DRO · Updated Dec 2026</sub>
