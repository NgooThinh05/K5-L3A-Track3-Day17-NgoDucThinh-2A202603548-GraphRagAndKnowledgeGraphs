# Benchmark results

25 questions · generator = MODEL_STRONG (`openai/gpt-6-luna-pro`) · judge = same model, judge cost excluded

prices (USD per 1M tokens in / out, as recorded per row): strong 0.1 / 0.5 · fast 0.1 / 0.5

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 34% | 0% | 15.16 | 1.0 | 3087 / 1743 | 0.0012 | 0 |
| flat | 84% | 93% | 6.90 | 1.0 | 4688 / 314 | 0.0006 | 0 |
| agentic | 86% | 92% | 11.70 | 2.5 | 5850 / 503 | 0.0008 | 0 |
| wiki | 74% | 98% | 6.72 | 1.0 | 5589 / 336 | 0.0007 | 0 |
| graph | 76% | 74% | 7.43 | 1.0 | 9709 / 313 | 0.0011 | 0 |
| hybrid | 86% | 98% | 7.76 | 1.0 | 10218 / 330 | 0.0012 | 0 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 25% | 75% | 100% | 50% | 100% | 100% |
| conflict (n=1) | 50% | 50% | 50% | 100% | 50% | 50% |
| cross_component (n=3) | 50% | 83% | 67% | 67% | 67% | 100% |
| multi_hop (n=4) | 38% | 88% | 88% | 75% | 62% | 75% |
| single_hop (n=13) | 35% | 92% | 96% | 73% | 77% | 85% |
| unanswerable (n=2) | 0% | 50% | 50% | 100% | 100% | 100% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| wiki | 122 | 196481 / 57022 | 790.6 | 0.3998 |
| graph | 110 | 816839 / 351922 | 1935.8 | 0.2576 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q02 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q03 | single_hop | 0.5 | 1.0 | 1.0 | 0.0 | 0.5 | 0.5 |
| q04 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q05 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q06 | multi_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q07 | aggregation | 0.5 | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 |
| q08 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q09 | cross_component | 0.5 | 0.5 | 0.5 | 0.0 | 1.0 | 1.0 |
| q10 | cross_component | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q11 | conflict | 0.5 | 0.5 | 0.5 | 1.0 | 0.5 | 0.5 |
| q12 | single_hop | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 |
| q13 | single_hop | 0.0 | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 |
| q14 | cross_component | 0.5 | 1.0 | 0.5 | 1.0 | 0.0 | 1.0 |
| q15 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q16 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 0.5 | 0.5 |
| q17 | multi_hop | 0.5 | 1.0 | 1.0 | 0.5 | 0.0 | 0.5 |
| q18 | multi_hop | 0.0 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 |
| q19 | single_hop | 0.5 | 1.0 | 1.0 | 0.5 | 0.5 | 0.5 |
| q20 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 |
| q21 | aggregation | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q22 | single_hop | 0.5 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q23 | multi_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q24 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q25 | unanswerable | 0.0 | 0.0 | 0.0 | 1.0 | 1.0 | 1.0 |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.
