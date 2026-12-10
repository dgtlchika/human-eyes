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

## Usage

Load `SKILL.md` as a skill for your agent, and have the agent use it at the start of research and deep-dives.
It works with the SKILL.md format supported by Claude Code, Codex, and similar tools.

## License

MIT
