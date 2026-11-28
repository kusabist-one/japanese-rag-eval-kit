# Benchmark Results — Japanese Document Q&A, 43-item suite (2026-11-25)

A self-designed evaluation of candidate models for on-premise Japanese document RAG Q&A, run by Kusabist LLC on a Mac Studio (M1 Max, 32 GB).

## Setup

- Documents: synthetic Japanese documents (fictional companies and products only).
- Questions: 43 in total — 21 basic (retrieval over the top 4 paragraphs) and 22 advanced (top 8 paragraphs), covering rule application, exception clauses, multi-document calculations, and date/deadline reasoning.
- Retrieval was identical for every model: Qwen3-Embedding-0.6B. For 40 of the 41 answerable questions, retrieval returned all paragraphs needed to answer, so differences below are generation-side, not retrieval-side.
- Same prompts and settings for every model; single run per model.

## Scores (out of 43)

| Model | Total | Advanced (of 22) | Peak memory | Median time / question | Generation speed |
|---|---|---|---|---|---|
| Inkling-2-Mini-Half | **42** | 22 | 13.2 GB | 57 s | — |
| Inkling 2 Mini (4-bit) | **42** | 22 | 21.7 GB | 41 s | 17.9 tok/s |
| Gemma 4 12B (thinking off) | 38 | 18 | 8.1 GB | 8 s | 31.9 tok/s |
| GPT-OSS Swallow 20B (thinking low) | 38 | 18 | — | fast | — |
| Qwen3.5 9B (thinking off) | 33 | 14.5 | — | fastest | — |

## Notes per model

- **Inkling 2 Mini (both builds)** — The only models to clear the advanced scenarios in full: exception clauses, cross-document calculations and deadline reasoning all held up. The full 4-bit build peaked at 21.7 GB and, under memory contention on a 32 GB machine, one question took 1,723 s; the Half build (13.2 GB) avoids that but pays ~11 s per question to expert swapping. Quality leader, speed is the open problem.
- **Gemma 4 12B** — Fast (median 8 s/question), concise answers, small footprint. Losses concentrated in multi-document calculations and date/deadline reasoning.
- **GPT-OSS Swallow 20B** — Fast, but answers showed formula-notation leakage, repetition and Japanese breakdowns; not suitable for customer-facing answers as-is.
- **Qwen3.5 9B** — Fastest, but scored 0/3 on the exception-clause scenario and missed a calculation item; not suitable as the primary model for rules-and-regulations Q&A.

## Known failure case (all suites should publish one)

On the battery-life item (B1), both Inkling builds and Qwen3.5 9B multiplied an unsupported "15% improvement" figure and concluded a battery life of ~20.7 months that appears nowhere in the documents. Gemma 4 and Swallow avoided inventing the number. This is exactly the failure mode the 20-question kit's unanswerable items are designed to catch, and a target for post-training.

## Not yet tested

The 26–27B class candidates (Qwen3.8-27B, Gemma 4 26B) have not been run on this suite yet.
