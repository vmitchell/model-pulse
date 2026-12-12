# model-pulse

A daily check on the frontier AI models, built from public leaderboards that often disagree with each other.

Each day a GitHub Action pulls human-preference rankings (LMArena), a benchmark-based capability score (Epoch AI) and live serving data (OpenRouter). It puts them side by side and records what changed: a model sliding in the rankings, a price cut, or a provider quietly switching to lower-precision weights.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="chart-dark.svg">
  <img alt="Line chart of the best LMArena text rating per lab over the last 12 months, for Google, Anthropic, OpenAI and Meta" src="chart-light.svg">
</picture>

## Today

<!-- pulse:start -->
_Snapshot 2026-12-12 · LMArena published 2026-11-22_

| Model | LMArena text | LMArena WebDev | Epoch ECI | Providers | Uptime 24h | Cheapest output $/M | Precision |
|---|---|---|---|---|---|---|---|
| Gemini 4 Argon | #2 (1528) | #19 | 165.89 | 5 | 99.8% | $10.00 | — |
| Claude Opus 5.5 | #4 (1514) | #1 | 167.89 | 6 | 99.9% | $20.00 | — |
| Claude Fable 5.1 | #5 (1512) | #10 | 166.37 | 3 | 100% | $50.00 | — |
| Claude Sonnet 5.5 | #36 (1469) | #4 | 165.86 | 5 | 100% | $10.00 | — |
| GPT-6.1 Sol | #65 (1446) | #9 | 167.96 | 6 | 97.6% | $5.00 | — |
| GPT-6 Astra | #79 (1441) | #5 | 168.5 | 6 | 99.5% | $25.00 | — |
| Muse Wonder | #7 (1504) | #30 | 161.59 | 2 | 99.8% | $20.00 | — |
| Grok 4.7 | #163 (1401) | #31 | 156.46 | 6 | 100% | $6.00 | — |
| Kimi K3 | #28 (1475) | #24 | 158.41 | 29 | 99.6% | $3.50 | fp4/fp8/mxfp4 |
| Gemma 4 31B (open) | #74 (1443) | #128 | — | 21 | 99.5% | $0.10 | bf16/fp4/fp8/nvfp4 |

**Changes since the last snapshot**

- Gemini 4 Argon: WebDev rank 18 → 19
- Gemini 4 Argon: Epoch ECI 166.28 → 165.89
- Claude Opus 5.5: WebDev rank 2 → 1
- Claude Opus 5.5: Epoch ECI 168.27 → 167.89
- Claude Fable 5.1: WebDev rank 11 → 10
- Claude Fable 5.1: Epoch ECI 166.71 → 166.37
- Claude Sonnet 5.5: WebDev rank 3 → 4
- Claude Sonnet 5.5: Epoch ECI 166.15 → 165.86
- GPT-6.1 Sol: Epoch ECI 168.29 → 167.96
- GPT-6 Astra: Epoch ECI 168.87 → 168.5
- Muse Wonder: WebDev rank 28 → 30
- Muse Wonder: Epoch ECI 161.66 → 161.59
- Grok 4.7: WebDev rank 30 → 31
- Grok 4.7: Epoch ECI 156.21 → 156.46
- Grok 4.7: providers 5 → 6
- Kimi K3: WebDev rank 23 → 24
- Kimi K3: Epoch ECI 158.37 → 158.41
- Gemma 4 31B (open): WebDev rank 126 → 128
- Gemma 4 31B (open): providers 20 → 21
- Gemma 4 31B (open): precision bf16/fp4/fp8 → bf16/fp4/fp8/nvfp4
<!-- pulse:end -->

## How to read it

- **LMArena text / WebDev:** rank (and rating) from people blind-voting between two models' answers. The best variant counts (e.g. `High`/`Max` reasoning).
- **Epoch ECI:** the Epoch Capabilities Index, one score combining many benchmarks.
- **Providers / uptime / price / precision:** from OpenRouter's public endpoints API. Precision lists the number formats providers publicly declare (`bf16`, `fp8`, `fp4`). Lower precision is cheaper to serve and can cost quality.

When the leaderboards disagree, that's information, not noise. A model can top the benchmarks and still lose the chat vote.

## How it works

`pulse.py` (stdlib + `pyarrow`) runs daily in [`.github/workflows/pulse.yml`](.github/workflows/pulse.yml). It:

1. downloads the sources,
2. matches the models in [`models.json`](models.json) across them (each source names models differently),
3. appends every value to [`data/history.csv`](data/history.csv),
4. redraws the chart and this README.

A source that changes its format makes the run fail loudly instead of publishing wrong numbers. To track other models, edit `models.json`.

```bash
pip install pyarrow && python -m unittest && python pulse.py
```

## Data and credit

- [LMArena leaderboard dataset](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset), CC BY 4.0
- [Epoch AI, "Capabilities & benchmarking"](https://epoch.ai/benchmarks), CC BY 4.0
- [OpenRouter](https://openrouter.ai) public models API

Code: MIT.
