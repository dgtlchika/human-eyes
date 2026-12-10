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

## Usage

Load `SKILL.md` as a skill for your agent, and have the agent use it at the start of research and deep-dives.
It works with the SKILL.md format supported by Claude Code, Codex, and similar tools.

## License

MIT
