# model-pulse

A daily check on the frontier AI models, built from public leaderboards that often disagree with each other.

Each day a GitHub Action pulls human-preference rankings (LMArena), a benchmark-based capability score (Epoch AI) and live serving data (OpenRouter). It puts them side by side and records what changed: a model sliding in the rankings, a price cut, or a provider quietly switching to lower-precision weights.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="chart-dark.svg">
  <img alt="Line chart of the best LMArena text rating per lab over the last 12 months, for Google, Anthropic, OpenAI and Meta" src="chart-light.svg">
</picture>

## Today

<!-- pulse:start -->
_Snapshot 2026-12-16 · LMArena published 2026-12-15_

| Model | LMArena text | LMArena WebDev | Epoch ECI | Providers | Uptime 24h | Cheapest output $/M | Precision |
|---|---|---|---|---|---|---|---|
| Gemini 4 Argon | #3 (1531) | #22 | 165.78 | 2 | 92.9% | $20.00 | — |
| Claude Opus 5.5 | #5 (1511) | #2 | 167.79 | 6 | 99.5% | $20.00 | — |
| Claude Fable 5.1 | #6 (1510) | #11 | 166.3 | 3 | 99.9% | $50.00 | — |
| Claude Sonnet 5.5 | #37 (1469) | #5 | 165.82 | 5 | 100% | $10.00 | — |
| GPT-6.1 Sol | #66 (1446) | #10 | 167.89 | 6 | 96.8% | $5.00 | — |
| GPT-6 Astra | #74 (1444) | #6 | 168.35 | 6 | 100% | $25.00 | — |
| Muse Wonder | #9 (1505) | #33 | 161.51 | 2 | 99.9% | $20.00 | — |
| Grok 4.7 | #167 (1399) | #34 | 156.4 | 6 | 99.9% | $6.00 | — |
| Kimi K3 | #30 (1475) | #27 | 158.35 | 30 | 99.3% | $3.50 | fp4/fp8/mxfp4 |
| Gemma 4 31B (open) | #76 (1443) | #132 | — | 22 | 98.8% | $0.10 | bf16/fp4/fp8/nvfp4 |

**Changes since the last snapshot**

- Gemini 4 Argon: LMArena text rank 2 → 3
- Gemini 4 Argon: WebDev rank 21 → 22
- Gemini 4 Argon: Epoch ECI 165.89 → 165.78
- Gemini 4 Argon: providers 5 → 2
- Gemini 4 Argon: cheapest output $/M 10.0 → 20.0
- Claude Opus 5.5: LMArena text rank 4 → 5
- Claude Opus 5.5: Epoch ECI 167.89 → 167.79
- Claude Fable 5.1: LMArena text rank 5 → 6
- Claude Fable 5.1: Epoch ECI 166.37 → 166.3
- Claude Sonnet 5.5: LMArena text rank 36 → 37
- Claude Sonnet 5.5: Epoch ECI 165.86 → 165.82
- GPT-6.1 Sol: LMArena text rank 65 → 66
- GPT-6.1 Sol: Epoch ECI 167.96 → 167.89
- GPT-6 Astra: LMArena text rank 79 → 74
- GPT-6 Astra: Epoch ECI 168.5 → 168.35
- Muse Wonder: LMArena text rank 7 → 9
- Muse Wonder: WebDev rank 32 → 33
- Muse Wonder: Epoch ECI 161.59 → 161.51
- Grok 4.7: LMArena text rank 163 → 167
- Grok 4.7: WebDev rank 33 → 34
- Grok 4.7: Epoch ECI 156.46 → 156.4
- Kimi K3: LMArena text rank 28 → 30
- Kimi K3: WebDev rank 26 → 27
- Kimi K3: Epoch ECI 158.41 → 158.35
- Kimi K3: providers 29 → 30
- Gemma 4 31B (open): LMArena text rank 74 → 76
- Gemma 4 31B (open): WebDev rank 129 → 132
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
