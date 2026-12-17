# model-pulse

A daily check on the frontier AI models, built from public leaderboards that often disagree with each other.

Each day a GitHub Action pulls human-preference rankings (LMArena), a benchmark-based capability score (Epoch AI) and live serving data (OpenRouter). It puts them side by side and records what changed: a model sliding in the rankings, a price cut, or a provider quietly switching to lower-precision weights.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="chart-dark.svg">
  <img alt="Line chart of the best LMArena text rating per lab over the last 12 months, for Google, Anthropic, OpenAI and Meta" src="chart-light.svg">
</picture>

## Today

<!-- pulse:start -->
_Snapshot 2026-12-17 · LMArena published 2026-12-15_

| Model | LMArena text | LMArena WebDev | Epoch ECI | Providers | Uptime 24h | Cheapest output $/M | Precision |
|---|---|---|---|---|---|---|---|
| Gemini 4 Argon | #3 (1531) | #22 | 166.1 | 2 | 90% | $20.00 | — |
| Claude Opus 5.5 | #5 (1511) | #2 | 167.79 | 6 | 99.3% | $20.00 | — |
| Claude Fable 5.1 | #6 (1510) | #11 | 166.05 | 3 | 100% | $50.00 | — |
| Claude Sonnet 5.5 | #37 (1469) | #5 | 165.74 | 5 | 100% | $10.00 | — |
| GPT-6.1 Sol | #66 (1446) | #10 | 167.9 | 6 | 99.3% | $5.00 | — |
| GPT-6 Astra | #74 (1444) | #6 | 168.71 | 6 | 100% | $25.00 | — |
| Muse Wonder | #9 (1505) | #33 | 161.26 | 2 | 99.8% | $20.00 | — |
| Grok 4.7 | #167 (1399) | #34 | 156.51 | 6 | 99.9% | $6.00 | — |
| Kimi K3 | #30 (1475) | #27 | 158.38 | 29 | 99.7% | $7.50 | fp4/fp8/mxfp4 |
| Gemma 4 31B (open) | #76 (1443) | #132 | — | 23 | 98.7% | $0.10 | bf16/fp4/fp8/nvfp4 |

**Changes since the last snapshot**

- Gemini 4 Argon: Epoch ECI 165.78 → 166.1
- Claude Fable 5.1: Epoch ECI 166.3 → 166.05
- Claude Sonnet 5.5: Epoch ECI 165.82 → 165.74
- GPT-6.1 Sol: Epoch ECI 167.89 → 167.9
- GPT-6 Astra: Epoch ECI 168.35 → 168.71
- Muse Wonder: Epoch ECI 161.51 → 161.26
- Grok 4.7: Epoch ECI 156.4 → 156.51
- Kimi K3: Epoch ECI 158.35 → 158.38
- Kimi K3: providers 30 → 29
- Kimi K3: cheapest output $/M 3.5 → 7.5
- Gemma 4 31B (open): providers 22 → 23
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
