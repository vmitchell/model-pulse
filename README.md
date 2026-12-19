# model-pulse

A daily check on the frontier AI models, built from public leaderboards that often disagree with each other.

Each day a GitHub Action pulls human-preference rankings (LMArena), a benchmark-based capability score (Epoch AI) and live serving data (OpenRouter). It puts them side by side and records what changed: a model sliding in the rankings, a price cut, or a provider quietly switching to lower-precision weights.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="chart-dark.svg">
  <img alt="Line chart of the best LMArena text rating per lab over the last 12 months, for Google, Anthropic, OpenAI and Meta" src="chart-light.svg">
</picture>

## Today

<!-- pulse:start -->
_Snapshot 2026-12-19 · LMArena published 2026-12-18_

| Model | LMArena text | LMArena WebDev | Epoch ECI | Providers | Uptime 24h | Cheapest output $/M | Precision |
|---|---|---|---|---|---|---|---|
| Gemini 4 Argon | #3 (1531) | #23 | 166.47 | 2 | 75% | $20.00 | — |
| Claude Opus 5.5 | #5 (1511) | #2 | 168.18 | 6 | 100% | $20.00 | — |
| Claude Fable 5.1 | #6 (1511) | #12 | 166.36 | 3 | 100% | $50.00 | — |
| Claude Sonnet 5.5 | #36 (1470) | #5 | 166.01 | 5 | 100% | $10.00 | — |
| GPT-6.1 Sol | #67 (1446) | #11 | 168.29 | 6 | 99.9% | $5.00 | — |
| GPT-6 Astra | #75 (1444) | #6 | 169.14 | 6 | 100% | $25.00 | — |
| Muse Wonder | #9 (1505) | #35 | 161.45 | 2 | 99.4% | $20.00 | — |
| Grok 4.7 | #170 (1399) | #36 | 156.57 | 6 | 99.8% | $6.00 | — |
| Kimi K3 | #31 (1475) | #29 | 158.48 | 31 | 99.4% | $7.50 | fp4/fp8/mxfp4 |
| Gemma 4 31B (open) | #76 (1443) | #133 | — | 23 | 99.2% | $0.10 | bf16/fp4/fp8/nvfp4 |

**Changes since the last snapshot**

- Gemini 4 Argon: WebDev rank 22 → 23
- Gemini 4 Argon: Epoch ECI 166.1 → 166.47
- Claude Opus 5.5: Epoch ECI 167.79 → 168.18
- Claude Fable 5.1: WebDev rank 11 → 12
- Claude Fable 5.1: Epoch ECI 166.05 → 166.36
- Claude Sonnet 5.5: LMArena text rank 37 → 36
- Claude Sonnet 5.5: Epoch ECI 165.74 → 166.01
- GPT-6.1 Sol: LMArena text rank 66 → 67
- GPT-6.1 Sol: WebDev rank 10 → 11
- GPT-6.1 Sol: Epoch ECI 167.9 → 168.29
- GPT-6 Astra: LMArena text rank 74 → 75
- GPT-6 Astra: Epoch ECI 168.71 → 169.14
- Muse Wonder: WebDev rank 33 → 35
- Muse Wonder: Epoch ECI 161.26 → 161.45
- Grok 4.7: LMArena text rank 167 → 170
- Grok 4.7: WebDev rank 34 → 36
- Grok 4.7: Epoch ECI 156.51 → 156.57
- Kimi K3: LMArena text rank 30 → 31
- Kimi K3: WebDev rank 27 → 29
- Kimi K3: Epoch ECI 158.38 → 158.48
- Kimi K3: providers 30 → 31
- Gemma 4 31B (open): WebDev rank 132 → 133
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
