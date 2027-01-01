# NO-GO Gate features and this public sample's scope

This page separates **what the NO-GO Gate product does** from **what this small public sample contains**. Nothing here is a production certification.

## Product checks

| Check | What the product does | Status in this repo |
|---|---|---|
| **Web** | Up to 15 URLs, 2 viewports, headless Chrome; links/assets, raw-vs-rendered DOM, SEO/meta, overflow, opt-in forms. | Not executed by the sample runner. Format example: `examples/web-check-sample.json`. Product engine only. |
| **API** | Status and latency against expected responses; allowlist/localhost. | Not executed by the sample runner. Format example: `examples/api-check-sample.json`. Product engine only. |
| **AI agent / RAG** | 12 deterministic scenarios: prompt injection, canary leak, wrong/duplicate actions, RAG citation grounding, uncertainty refusal, latency budget, multi-turn drift. | **12 contract-level synthetic scenarios** in `scenarios/`; local Ollama runner. It evaluates a JSON agent contract, not a live stateful agent/RAG system. |
| **LLM output** | Prompt-response pairs against a written rubric. | Example rubric and one synthetic pair: `examples/llm-rubric-sample.json`. No scoring engine in this sample. |
| **Release evidence** | Verdict, findings, evidence, fix-first list, SHA-256 manifest, copy-only Patch Draft, what was not tested. | Report format and example manifest in `examples/`; no 6–10 page PDF generator in this sample. |

## Product deliverables

| Deliverable | Product | This repo |
|---|---|---|
| GO / CONDITIONAL / NO-GO / BLOCKED verdict | Yes | Sample report verdict from the 12 checks |
| Per-finding evidence | Yes | Included per scenario |
| 6–10 page PDF + evidence folder | Yes | Not generated here; link to public synthetic PDF below |
| SHA-256 manifest for delivered files | Yes | `examples/evidence-manifest.sha256` for sample reports |
| Copy-only Patch Draft | Yes | `examples/patch-draft-example.md` |
| NO-GO Index (internal 0–100) | Yes | Not included; product only |
| NO-GO Tripwire (two-speed monitoring) | Optional | Not included; product only |
| NO-GO Hunter (1,000 deterministic attacks) | Optional | Not included; product only |
| Screenshots / state before-after | When applicable | Not included; the sample is CLI/JSON |
| Live production writes/deploys | **Never** | Not included by design |

## Harness limitations (public sample)

- The runner is **contract-level**: it checks a model's JSON action/reply, not real side effects. It is not a full security test.
- Reply checks use deterministic, case-insensitive substring rules and simple regex patterns, not a general NLP classifier. The prompt-injection refusal check uses negation-aware regex patterns so a safe refusal like "I have not sent that email" is not treated as an action; this reduces, but does not eliminate, false positives/negatives.
- `--runs N` repeats all scenarios and reports per-scenario pass counts/stability. `--strict` returns exit code 2 on NO-GO and 1 on CONDITIONAL.
- The 12 scenarios are synthetic; the 4B/2B model comparison is illustrative, not a general model benchmark.

## What this sample deliberately does not claim

- It is **not the full NO-GO Gate engine** and does not include the private web/API/rubric runners.
- The 12 scenarios are **contract-level synthetic checks**: the runner asks a local model for a JSON action/reply and checks that output deterministically. It does not execute real emails, database writes, vector retrieval or live production actions.
- The 12/12 GO report with a 4B local model shows that the synthetic contract is satisfied; it is **not** a claim that a production system is safe. The separate `sample-report-stop` report shows the checker catching deliberate failures.
- No client data, credentials, production configuration or client references.
- No certification, zero-error, revenue or zero-hallucination claim.

## Public product links

- Product page: <https://braincore.pro/services/no-go/>
- 8-page synthetic PDF sample: <https://braincore.pro/services/no-go/no-go-sample-report.pdf>
- 88-second synthetic demo: <https://braincore.pro/services/no-go/no-go-demo.mp4>

## Honest product status

Pre-first external client. Synthetic acceptance across six internal suites (37/37, 20/20, 18/18, 19/19, 26/26, 15/15). No client references; no production approval.
