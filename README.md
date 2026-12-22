# model-pulse

A daily check on the frontier AI models, built from public leaderboards that often disagree with each other.

Each day a GitHub Action pulls human-preference rankings (LMArena), a benchmark-based capability score (Epoch AI) and live serving data (OpenRouter). It puts them side by side and records what changed: a model sliding in the rankings, a price cut, or a provider quietly switching to lower-precision weights.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="chart-dark.svg">
  <img alt="Line chart of the best LMArena text rating per lab over the last 12 months, for Google, Anthropic, OpenAI and Meta" src="chart-light.svg">
</picture>

## Today

<!-- pulse:start -->
_Snapshot 2026-12-22 · LMArena published 2026-12-20_

| Model | LMArena text | LMArena WebDev | Epoch ECI | Providers | Uptime 24h | Cheapest output $/M | Precision |
|---|---|---|---|---|---|---|---|
| Gemini 4 Argon | #3 (1531) | #24 | 166.49 | 2 | 87.5% | $20.00 | — |
| Claude Opus 5.5 | #6 (1510) | #2 | 168.29 | 6 | 100% | $20.00 | — |
| Claude Fable 5.1 | #5 (1511) | #14 | 166.24 | 3 | 100% | $50.00 | — |
| Claude Sonnet 5.5 | #36 (1470) | #6 | 165.92 | 5 | 100% | $10.00 | — |
| GPT-6.1 Sol | #67 (1446) | #12 | 168.02 | 6 | 100% | $5.00 | — |
| GPT-6 Astra | #75 (1443) | #7 | 169.43 | 6 | 100% | $25.00 | — |
| Muse Wonder | #9 (1505) | #37 | 161.67 | 2 | 99.9% | $20.00 | — |
| Grok 4.7 | #171 (1398) | #39 | 156.23 | 6 | 99.5% | $6.00 | — |
| Kimi K3 | #32 (1475) | #30 | 158.37 | 31 | 99.8% | $7.50 | fp4/fp8/mxfp4/nvfp4 |
| Gemma 4 31B (open) | #76 (1443) | #137 | — | 22 | 99.6% | $0.10 | bf16/fp4/fp8/nvfp4 |

**Changes since the last snapshot**

- Gemini 4 Argon: WebDev rank 23 → 24
- Gemini 4 Argon: Epoch ECI 166.47 → 166.49
- Claude Opus 5.5: LMArena text rank 5 → 6
- Claude Opus 5.5: Epoch ECI 168.18 → 168.29
- Claude Fable 5.1: LMArena text rank 6 → 5
- Claude Fable 5.1: WebDev rank 12 → 14
- Claude Fable 5.1: Epoch ECI 166.36 → 166.24
- Claude Sonnet 5.5: WebDev rank 5 → 6
- Claude Sonnet 5.5: Epoch ECI 166.01 → 165.92
- GPT-6.1 Sol: WebDev rank 11 → 12
- GPT-6.1 Sol: Epoch ECI 168.29 → 168.02
- GPT-6 Astra: WebDev rank 6 → 7
- GPT-6 Astra: Epoch ECI 169.14 → 169.43
- Muse Wonder: WebDev rank 35 → 37
- Muse Wonder: Epoch ECI 161.45 → 161.67
- Grok 4.7: LMArena text rank 170 → 171
- Grok 4.7: WebDev rank 36 → 39
- Grok 4.7: Epoch ECI 156.57 → 156.23
- Kimi K3: LMArena text rank 31 → 32
- Kimi K3: WebDev rank 29 → 30
- Kimi K3: Epoch ECI 158.48 → 158.37
- Kimi K3: precision fp4/fp8/mxfp4 → fp4/fp8/mxfp4/nvfp4
- Gemma 4 31B (open): WebDev rank 133 → 137
- Gemma 4 31B (open): providers 23 → 22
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
