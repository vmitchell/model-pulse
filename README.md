# model-pulse

A daily check on the frontier AI models, built from public leaderboards that often disagree with each other.

Each day a GitHub Action pulls human-preference rankings (LMArena), a benchmark-based capability score (Epoch AI) and live serving data (OpenRouter). It puts them side by side and records what changed: a model sliding in the rankings, a price cut, or a provider quietly switching to lower-precision weights.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="chart-dark.svg">
  <img alt="Line chart of the best LMArena text rating per lab over the last 12 months, for Google, Anthropic, OpenAI and Meta" src="chart-light.svg">
</picture>

## Today

<!-- pulse:start -->
_Snapshot 2026-12-29 · LMArena published 2026-12-28_

| Model | LMArena text | LMArena WebDev | Epoch ECI | Providers | Uptime 24h | Cheapest output $/M | Precision |
|---|---|---|---|---|---|---|---|
| Gemini 4 Argon | #3 (1532) | #25 | 166.6 | 2 | 100% | $20.00 | — |
| Claude Opus 5.5 | #6 (1510) | #3 | 168.58 | 6 | 100% | $20.00 | — |
| Claude Fable 5.1 | #5 (1510) | #14 | 166.55 | 3 | 100% | $50.00 | — |
| Claude Sonnet 5.5 | #38 (1469) | #7 | 166.08 | 5 | 100% | $10.00 | — |
| GPT-6.1 Sol | #69 (1446) | #13 | 168.3 | 6 | 99.6% | $5.00 | — |
| GPT-6 Astra | #78 (1443) | #8 | 169.69 | 6 | 100% | $25.00 | — |
| Muse Wonder | #9 (1505) | #38 | 161.68 | 3 | 95.4% | $20.00 | — |
| Grok 4.7 | #170 (1401) | #39 | 156.37 | 6 | 100% | $6.00 | — |
| Kimi K3 | #31 (1475) | #31 | 158.48 | 28 | 99.8% | $7.50 | fp4/fp8/mxfp4/nvfp4 |
| Gemma 4 31B (open) | #80 (1443) | #140 | — | 21 | 99.2% | $0.10 | fp4/fp8/nvfp4 |

**Changes since the last snapshot**

- Gemini 4 Argon: Epoch ECI 166.5 → 166.6
- Claude Opus 5.5: Epoch ECI 168.29 → 168.58
- Claude Fable 5.1: Epoch ECI 166.26 → 166.55
- Claude Sonnet 5.5: LMArena text rank 37 → 38
- Claude Sonnet 5.5: Epoch ECI 165.94 → 166.08
- GPT-6.1 Sol: LMArena text rank 68 → 69
- GPT-6.1 Sol: Epoch ECI 168.0 → 168.3
- GPT-6 Astra: LMArena text rank 77 → 78
- GPT-6 Astra: Epoch ECI 169.43 → 169.69
- Muse Wonder: LMArena text rank 7 → 9
- Muse Wonder: Epoch ECI 161.66 → 161.68
- Grok 4.7: LMArena text rank 173 → 170
- Grok 4.7: Epoch ECI 156.2 → 156.37
- Kimi K3: Epoch ECI 158.36 → 158.48
- Gemma 4 31B (open): LMArena text rank 78 → 80
- Gemma 4 31B (open): WebDev rank 138 → 140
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
