# 60-day development plan — NO-GO Gate public sample

**Purpose:** turn this public sample into a reproducible 60-day benchmark of open-weight models and agent/RAG workflows, using local Ollama for development and, if granted, a modest AI Factory allocation for the parallel runs.

## Days 1–30 — make the sample run consistently

- Keep the 12 synthetic scenarios and JSON agent contract in this repository.
- Add a small runner that records per-scenario actions, replies, latency, findings and a SHA-256 manifest.
- Run the sample on 2–3 local open-weight models (for example Qwen3.5 4B, Qwen3.5 9B and Qwen3-Coder 30B-Q3) with one model at a time.
- Fix harness bugs and document false positives/negatives.
- Publish the first synthetic report and the exact run command.

## Days 31–60 — bounded benchmark and evidence

- Run the 12 scenarios across the 3 models with repeated runs.
- Compare model versions and record latency and failure patterns.
- Publish a public synthetic benchmark summary, an anonymised failure-mode taxonomy and methodology notes.
- Add a contribution guide and a short "what this does not prove" section.
- Keep all data synthetic; no client data, no credentials.

## Resource framing

- **Local development:** Ollama only; $0; one model at a time.
- **If an AI Factory / cloud allocation is granted:** request a 2-month project allocation with a modest, capped budget — for example, a Playground allocation of roughly 150–300 GPU hours on a single system, or a 2-month starter credit/token package. Resource use is for batch evaluation, not production deployment.
- **Outputs:** public benchmark summary, reproducible harness, methodology notes, failure taxonomy.
- **Not requested:** investment, equity, formal partnership, or production approval.

## Honest status

- The sample is a public synthetic companion to NO-GO Gate, not the full production engine.
- The product has 0 paid external clients, synthetic acceptance evidence only, and is not production-approved.
- The repo does not claim certification, zero bugs, zero hallucinations or client results.
