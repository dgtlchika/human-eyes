# Human Eyes

**Before the data, the practitioner's eye.**
（データの前に、現場の目を。）

[日本語版 README](README.ja.md)

Data only reflects what can be measured.
But people who win in the field are sometimes looking at things that do not exist as columns in the data.

Human Eyes is a skill that makes an AI agent start its research and analysis not from data,
but from **practitioners' observations**.

In one sentence, its job is this: **Translating the vague language of the field into a form that can be verified.**（日本語の曖昧な現場言葉を、検証できる形に翻訳する）

## What this skill does

When research begins, the skill makes the agent follow these steps:

1. **Reframe the question** — Not "how do we win?", but "what are the people who get results looking at, at the moment they decide?"
2. **Collect practitioners' observations** — Pick them up from primary sources: their own posts, explanations, and discussions
3. **Take stock of the observations** — What they are looking at / why they believe it works / how confident they are
4. **Translate into measurable form** — Reduce each observation to definitions of variables, conditions, and thresholds. Anything that cannot be translated is explicitly marked "unmeasurable" and set aside (never force it into numbers)
5. **Cross-check against the data** — Classify each observation as consistent / unverified / contradictory. Contradictions are the most valuable (a practitioner's illusion, or a gap in the data?)
6. **Turn them into hypotheses and send them to verification** — Priority is "practitioner's confidence × ease of measurement"

## How it was born

Exploring how to win at boat racing (kyotei) with data alone, I tried more than 17,000 combinations of conditions,
and never found one that pushed the return rate above 100%.

Then I reset the starting point to "what are practitioners looking at?" — and:

- The observation "boats that had major parts replaced perform worse, yet the market rates them higher" was backed up as a statistically significant mispricing by the market
- The observation "exhibition runs should be read relatively, within the same race, not as absolute values" became the starting point for new hypotheses
- On the other hand, observations like "judging arm length from slit photos" could not be translated into measurable form, so they were explicitly marked "unmeasurable" and set aside

Angles that data exploration alone never produced came from the human eye.

## Track record: a two-gate verdict

Verified observations are classified on **two axes**, not one: whether the phenomenon is real,
and whether any marginal value remains against the market / existing baselines.

The second axis exists because a one-dimensional scoreboard is dishonest either way.
An observation can be *real* and still be worthless as an edge — the market may already
have priced it in. Counting it as a "hit" inflates the record; counting it as a "miss"
denies that the practitioner's eye was right.

Of the 51 observations whose verification is complete, the second axis gives:

- **① Real & unpriced edge (adopted into the model): 7**
- **② Real, but priced in — or marginal effect negligible (not adopted): 6**
- **③ Phenomenon rejected: 8**
- **④ Unmeasurable, kept separate: 14**
- **Pending classification: 16**

Two specimens of category ②:

- **HE-5, the "race-day commitment signature"** — individual racers differ in how much
  harder they commit at the start in the real race than in the exhibition run.
  As a standalone law it survived a falsification test over 99,146 races.
  But added to a residual model that already knows the market odds, its marginal
  contribution was effectively zero. The phenomenon is real — and already in the price.
- **The season-end × accident-rate borderline** — racers sitting near the accident-rate
  cutoff late in a grading period do start measurably more conservatively
  (+0.0228 s, statistically significant). The market, however, had already priced it in.

The rule this enforces: **statistical significance alone never earns adoption.
If the marginal contribution over the baseline is zero, the observation is recorded
honestly as category ② and kept out of the model.**

## Field test #11: the lens, tested as a whole — it did not move the model

Until then, each observation had been tested one law at a time. In December 2026 we ran a
pre-registered ablation that fed **all five boat-racing laws (HE-1–HE-5) into a residual
model at once** — market odds as a fixed offset, the model learning only the gap to the
market — and judged it on a single, untouched test period (Jan 2025 – Nov 2026,
99,269 races).

The verdict, stated plainly: **the lens as a whole did not work.**

- The five laws' pure contribution was **not detected**: test log-loss improved by
  −0.00009 against a pre-registered pass bar of −0.0005. The full model did improve in
  all 23 test months — but at roughly a fifth of the required magnitude. Almost all of
  that improvement came from two market-dynamics features (odds velocity, and the
  divergence between the win pool and the other pools). The block of twelve Human Eyes
  features added −0.0000008 — indistinguishable from zero.
- The final acceptance gate also **failed, narrowly**: a return rate of 113.72% on
  5,660 bets passed, but the 95% confidence-interval lower bound was 98.12%
  (bar: 98.5%) and profitable months were 14 of 23 (bar: 15).
- The underlying strategy itself held up (return rate 113–114% on the test period) —
  driven by market dynamics, not by the lens.

Tested one by one under pre-registered falsification conditions, the five laws fared
differently:

| Law | Verdict |
|---|---|
| HE-1 Mechanic skill × parts replacement | **Rejected** — the skill score showed no stability across eras (rank correlation 0.069, below the 0.10 bar) |
| HE-2 Running style × race-plan mismatch | **Rejected** — the mismatch group did not underperform as the law predicted |
| HE-3 TiltShock | **Survived** — outsized tilt jumps: breakout-win rate 2.62% → 6.56%, trifecta (that boat first) ROI +7.24 pt |
| HE-4 Wall-collapse trigger | **Rejected** — the favourite's win rate moved by only ~1 pt, far below the bar |
| HE-5 Race-day commitment signature | **Survived** as a standalone law (start-rank prediction error improved, 95% CI excluding zero) — but its marginal contribution over the market baseline is zero, so it sits in gate ② and stays out of the model |

One secondary finding: opening an extension slot for long shots (odds above 60×)
grew bet volume by +27% without diluting the return rate — on a small sample
(18 hits), so we record it without claiming it.

So the lens is not kept as a bundle. **Only HE-3 and HE-5 remain — the two that
survived individual falsification — and HE-5 is kept as knowledge, not as a model
feature.** The run also exposed a measurement bug on our side (a prediction offset
in our ML library being silently ignored); it is documented in the case study, and
the equivalent model recomputed with the fix still returned 114.19% on the same
test period.

Full write-up (in Japanese): [CASE_STUDY.md](CASE_STUDY.md)

## Usage

Load `SKILL.md` as a skill for your agent, and have the agent use it at the start of research and deep-dives.
It works with the SKILL.md format supported by Claude Code, Codex, and similar tools.

## License

MIT
