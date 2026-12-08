# Temida — a Polish legal language model trained from scratch

**Most "Polish" language models are foreign models — Chinese, French or American — fine-tuned on Polish text. Temida is not.** We pre-train our own model from zero: Polish data, our own tokenizer, our own architecture, our own weights. Nothing underneath it comes from someone else's model.

The domain is Polish law and tax: Temida finds the right provision itself, answers in plain language with a citation of the law in force — and says so when it cannot find a reliable source.

> **Status: Temida Aplikant in training.** This repository is a public overview. Source code, model weights, training data, methods, architecture and configuration are proprietary to [Antillia Tech](https://antillia.tech).

## In numbers

| | |
|---|---|
| Training corpus | 12.6 M documents, 25 B tokens — cleaned, deduplicated, anonymised |
| Own tokenizer | 1.30 tokens per Polish legal word; the same legal text needs 1.51× more tokens with Bielik v3 PL (APT4), 1.85× with GPT-4o / GPT-5 and 2.42× with Bielik 11B v3.2 (Mistral 7B base) |
| Released line | Temida 0.9: 150 M parameters, 15 B training tokens, one RTX 3080 (10 GB) |
| In training | **Temida Aplikant**: 660 M parameters in total, new architecture, agentic |
| Next | **Temida Asesor**: 1.1 B parameters in total, starts right after Aplikant |
| Benchmark | 4 500 official Polish legal entrance-exam questions (bar, legal adviser, notary, bailiff) + ~800 real people's questions from legal forums, all held out from training |
| Contamination check | 0 of 2 942 exam questions found in the training data |
| Built-in search | the model itself names the right article: top 3 for real forum questions 2–3× more often than Bielik SPLADE (polish-splade base) |

## Versions

Temida grows like a lawyer: numbered steps first, then ranks.

| Version | Size | What it brought | Result |
|---|---|---|---|
| Temida 0.6 | 150 M, 3 B tokens | first working model, own tokenizer, citations of the law in force | exams 71–80 % with search, 61 % without; a general model ~30× larger: 53 % |
| Temida 0.7 | 150 M, 3 B tokens | article search learned inside the model, staged training | foundation for the next steps |
| Temida 0.9 | 150 M, 15 B tokens | 5× more data, better in-model search, training on verified tasks, answers in its own words | **79.4 %** on the exams; Bielik 11B v3.2 (Mistral 7B base) without retrieval: 74.0 % ¹ |
| **Temida Aplikant** | 660 M total | own new architecture; an agent: searches, opens provisions, computes deadlines and amounts, checks its answer | in training |
| **Temida Asesor** | 1.1 B total | architecture tuned for accuracy, narrow legal specialisation and agentic work | starts after Aplikant |

1. Exams: 1 350-question development split of the official entrance exams (the rest stays untouched); Bielik measured on a 300-question sample. Pass mark: 66.7 %.

<details>
<summary>Early post-training releases of the 150 M base (R1–R6)</summary>

| Release | Exams, with search | Article + verbatim quote | Real tax questions | Without Polish letters | People's own questions |
|---|---|---|---|---|---|
| Base (pre-trained only) | 57.2 % | – | – | – | – |
| R1 | 61.1 % | 93 / 100 | 2 / 200 | 56 / 100 | – |
| R2 | 61.3 % | 92 / 100 | 122 / 200 | 83 / 100 | 0 / 181 |
| R3 | **72.2 %** | 92 / 100 | 102 / 200 | 85 / 100 | 0 / 181 |
| R4 | 69.6 % | 90 / 100 | **124 / 200** | 81 / 100 | 6 / 181 |
| R5 | 70.2 % | **95 / 100** | 121 / 200 | **87 / 100** | 11 / 421 |
| R6 = Temida 0.6 | 71.0 % | 90 / 100 | 119 / 200 | 86 / 100 | **31 / 421** |

</details>

## Where we are going

1. **Temida Aplikant** — the first agent: plans, searches, opens and checks provisions on its own.
2. **Temida Asesor** — the next step of growth, started as soon as Aplikant finishes.
3. **Controlled growth** — a larger model only after the smaller one proves the recipe on real questions and exams; better architecture instead of blind scaling.
4. **Pilots** — local deployments with law firms and in-house legal teams; data never leaves the client.

## What we plan to build on it

We do not plan another chatbot that "talks nicely". We plan narrow AI tools for real work, with our own model inside:

- **Legal and tax assistant** — answers with verifiable citations of the law in force on a given date.
- **Documents** — reading, extracting, filling in and sorting Polish documents for offices, accounting firms and law firms.
- **Agents** — automating routine work inside the client's own software.

Why it matters for a client:

- **Made for Polish** — Polish language and Polish law are the core of the model, not an add-on.
- **Cheaper to run** — a small specialised model on an ordinary computer instead of paying per query to a large general one.
- **Data stays with the client** — the model runs locally; nothing has to leave the company.
- **Tuned per client** — the model is licensed, and each client can get a version polished for their task.

## For investors and partners

The recipe works and the models keep growing. What limits us now is compute and time, not ideas. Capital goes into GPUs, data and the team — and the tools built on Temida are a business for our partners too, not only for us.

**We are open to investors and partners.** Contact: [antillia.tech](https://antillia.tech) · kontakt@antillia.tech · [LinkedIn (CTO)](https://www.linkedin.com/in/antilliatechcto/) · [LinkedIn (CEO)](https://www.linkedin.com/in/ceo-mark-tamila-noctalis/)

## How the system is organised

```mermaid
flowchart LR
    A[Public legal sources] --> B[Acquisition]
    B --> C[Cleaning & anonymisation]
    C --> D[Tokenizer]
    D --> E[Pre-training]
    E --> F[Post-training on verified tasks]
    E --> G[Built-in article search]
    F --> H[Agent: search, open, compute, check]
    G --> H
    H --> I[Answer with citation]
```

| Stage | What happens |
|---|---|
| Acquisition | Collecting publicly available legal texts from official sources, with a registry of sources and their licences |
| Cleaning | Text extraction, normalisation, deduplication, quality filtering |
| Privacy | Personal data detected and anonymised before training |
| Tokenizer | Own tokenizer built for Polish legal text |
| Pre-training | Own architecture trained from scratch on one consumer GPU; only real texts, no text generated by other AI models |
| Search | The model itself names the right provision, aware of which version was in force on a given date |
| Post-training | Verified tasks with automatic checks: the right provision, real citations, no invented articles |
| Serving | Gateway with streaming responses, queueing and rate limiting |

## Engineering practices

- Python 3.12, locked dependencies, CLI for every pipeline stage
- Static checks (linting, formatting, strict type checking) and automated tests: unit, integration, golden-file and property-based
- Continuous integration on every push
- Resumable, deterministic training runs with atomic checkpoints
- Defensive I/O: atomic writes, disk-space guards, path-traversal protection
- Parts of data processing implemented in Rust for throughput
- Polite data collection: respects `robots.txt` and rate limits
- Benchmark questions are removed from training data to avoid contamination
- The gateway listens only locally and is exposed through a tunnel; message contents are not logged

## What is not here

Model weights, code, datasets, architecture details, training methods and recipes. These stay private.
