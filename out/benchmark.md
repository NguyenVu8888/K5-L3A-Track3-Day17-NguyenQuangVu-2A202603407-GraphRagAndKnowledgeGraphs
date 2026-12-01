# Benchmark results

25 questions · generator = MODEL_STRONG (`gpt-6.2-sol`) · judge = same model, judge cost excluded

prices (USD per 1M tokens in / out, as recorded per row): strong 2 / 10 · fast 0.1 / 0.5

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 32% | 0% | 15.47 | 1.0 | 67 / 41 | 0.0005 | 0 |
| flat | 86% | 93% | 15.09 | 1.0 | 1146 / 55 | 0.0028 | 0 |
| agentic | 88% | 92% | 36.72 | 2.3 | 2361 / 84 | 0.0026 | 0 |
| wiki | 68% | 98% | 16.11 | 1.0 | 1959 / 54 | 0.0045 | 0 |
| graph | 82% | 90% | 16.21 | 1.0 | 2701 / 50 | 0.0059 | 0 |
| hybrid | 86% | 98% | 16.52 | 1.0 | 2793 / 53 | 0.0061 | 0 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 25% | 75% | 100% | 25% | 75% | 75% |
| conflict (n=1) | 0% | 50% | 50% | 100% | 100% | 100% |
| cross_component (n=3) | 50% | 67% | 67% | 50% | 67% | 67% |
| multi_hop (n=4) | 50% | 88% | 88% | 88% | 62% | 88% |
| single_hop (n=13) | 31% | 92% | 92% | 65% | 88% | 88% |
| unanswerable (n=2) | 0% | 100% | 100% | 100% | 100% | 100% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| wiki | 132 | 241410 / 65833 | 2739.8 | 0.5133 |
| graph | 110 | 147055 / 51311 | 2261.7 | 0.8072 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q02 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q03 | single_hop | 0.5 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q04 | single_hop | 0.5 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q05 | single_hop | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q06 | multi_hop | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q07 | aggregation | 0.5 | 0.5 | 1.0 | 0.5 | 0.5 | 0.5 |
| q08 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q09 | cross_component | 0.5 | 0.5 | 0.5 | 0.0 | 1.0 | 0.5 |
| q10 | cross_component | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q11 | conflict | 0.0 | 0.5 | 0.5 | 1.0 | 1.0 | 1.0 |
| q12 | single_hop | 0.0 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 |
| q13 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q14 | cross_component | 0.5 | 0.5 | 0.5 | 0.5 | 0.0 | 0.5 |
| q15 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q16 | single_hop | 0.5 | 0.5 | 1.0 | 0.5 | 0.5 | 0.5 |
| q17 | multi_hop | 0.5 | 1.0 | 1.0 | 1.0 | 0.5 | 1.0 |
| q18 | multi_hop | 0.0 | 0.5 | 0.5 | 0.5 | 0.0 | 0.5 |
| q19 | single_hop | 0.5 | 1.0 | 0.5 | 0.5 | 0.5 | 0.5 |
| q20 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q21 | aggregation | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q22 | single_hop | 0.5 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q23 | multi_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q24 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q25 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.
