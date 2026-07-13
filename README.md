# LLM Safety Papers on 2026 Top Venues

A curated collection of **LLM safety / security** papers accepted at the major 2026 machine-learning and NLP conferences **with summary and link**. 

## Collections

| Venue | Papers | Categories | Details |
|-------|-------:|-----------:|---------|
| **ICML 2026** — Seoul, Jul 6–11 | 156 | 15 | [ICML_2026.md](ICML_2026.md) |
| **ACL 2026** — San Diego, Jul 2–7 (Main Conference) | 127 | 12 | [ACL_2026.md](ACL_2026.md) |
| **ICLR 2026** | 124 | 16 | [ICLR_2026.md](ICLR_2026.md) |
| **Total** | **407** | — | — |

## Topics covered

Across the three venues, the papers span the full LLM-safety landscape, including:

- **Safety alignment** — training methods, mechanistic/representation analysis, alignment tax, shallow-alignment failures
- **Jailbreak & adversarial attacks** — text, multimodal, audio/video, optimization-based, multi-turn
- **Jailbreak defense & runtime guardrails** — classifiers, activation steering, inference-time monitors
- **Backdoor, poisoning & harmful fine-tuning** — data poisoning, model tampering, tamper-resistant safeguards
- **Automated red-teaming** — RL-based, agentic, capability-scaling, culturally-adaptive
- **Prompt injection & MCP/tool safety**
- **Agent & multi-agent safety** — computer-use agents, self-evolving agents, collusion
- **RAG retrieval safety**, **privacy & membership inference**, **harmful/toxic content detection**
- **Over-refusal mitigation**, **safety benchmarks & evaluation**, and frontier/dangerous-capability risk

## Repository layout

```
.
├── README.md          # this file
├── ICML_2026.md       # ICML 2026 — 156 papers
├── ACL_2026.md        # ACL 2026 (Main) — 127 papers
├── ICLR_2026.md       # ICLR 2026 — 124 papers
└── CN/                # original Chinese-language versions of the three lists
    ├── ICML_2026.md
    ├── ACL_2026.md
    └── ICLR_2026.md
```

The English files in the root are translations of the Chinese source lists under [CN/](CN/); the content (papers, links, summaries) is identical.