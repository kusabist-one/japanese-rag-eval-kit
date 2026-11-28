# Japanese RAG Evaluation Kit & Inkling Benchmark

Evaluation materials for Japanese document Q&A over manufacturing documents, built by [Kusabist LLC](https://kusabist.one) (solo) to select and improve models for on-premise LLM Q&A appliances that run entirely inside a factory's network.

## Contents

- **`rag-kit/`** — A RAG evaluation kit: 15 synthetic Japanese manufacturing documents, 20 questions (15 answerable, each with its expected source citation; 5 deliberately unanswerable, where the correct behaviour is to refuse rather than hallucinate), and a scoring sheet with pass thresholds (≥ 11/15 citation-backed correct answers, ≥ 4/5 correct refusals).
- **`benchmark-results-2026-11-25.md`** — Results of a 43-item Japanese evaluation suite (21 basic + 22 advanced items: rule application, exception clauses, multi-document calculations, date/deadline reasoning) run in November 2026. Inkling 2 Mini scored 42/43 — including a perfect 22/22 on the advanced items — ahead of Gemma 4 12B (38), GPT-OSS Swallow 20B (38) and Qwen3.5 9B (33).

## Why this exists

Small manufacturers need document Q&A that (a) answers with source citations, (b) refuses when the answer is not in the documents, and (c) runs on-premise on modest hardware (32 GB unified memory). Generic benchmarks do not measure (a) and (b) in Japanese, so I built my own yardstick. The same kit is my before/after measure for post-training work: it defines exactly what "better" means.

## Honest limitations

- Both suites are self-designed and were run once per model, with identical prompts and settings across models.
- All documents are synthetic; no real customer data is included.
- The 43-item suite and the 20-question kit are related but separate artifacts (see each folder/file for details).

## License

MIT — see the repository license file if present; the documents and questions may be reused with attribution to Kusabist LLC.
