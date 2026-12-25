# Prompt Eval Lab — manual edition

[![skills.sh](https://skills.sh/b/WinSoftLabs30/prompt-eval-lab-skill)](https://skills.sh/WinSoftLabs30/prompt-eval-lab-skill)

**A manual method for comparing prompt variants: 8 test cases, a weighted 0-4 rubric, honest grading and a scored verdict.**

This is the free manual edition by WinSoftLabs. It is a skill file (plus this README) —
no scripts, no dependencies, no API keys. Your agent reads `SKILL.md` and runs the
evaluation with you: build a test set, use the rubric, grade outputs, do the weighted
arithmetic and report the winner with caveats.

## What's inside

- `SKILL.md` — the full method:
  - when to use it (two or more variants) and when not to (a single prompt, no variants)
  - the 8 case kinds: normal, minimal, edge, ambiguous/missing info, long input, format
    stress, tricky/failure, domain-specific
  - the rubric: task accuracy 30, completeness 20, format 15, constraints 15, missing
    info 10, readability 10, with 0-4 anchors for each
  - how to run each variant on each case and grade the outputs honestly
  - the weighted-score formula with a worked example, the tie rule (top two within 2.0
    points is a tie), confidence rules and the report shape
- `LICENSE` — MIT No Attribution (MIT-0), Copyright 2026 WinSoftLabs.

## Install / use

```
npx skills add WinSoftLabs30/prompt-eval-lab-skill
```

Or copy `SKILL.md` into your agent's skills folder (for example `.opencode/skills/`, or
wherever your agent loads SKILL.md files from), or paste it into the conversation when
you want to compare prompt variants.

Example ask:

> "Here are two versions of my support-triage prompt. Which one is better? Use Prompt
> Eval Lab to build cases, grade the outputs and tell me."

## What it is good for

- Choosing between two or three rewrites of the same prompt.
- Deciding whether a prompt change actually improved anything.
- Giving an agent a repeatable way to grade outputs instead of vibes.

## Honest limits

- The scores come from whoever grades the outputs — here, you or your agent. This manual
  edition does not run models or compute anything automatically.
- The rubric checks the task, format, constraints and clarity; it does not verify facts.
- A rubric and eight cases are a smoke test, not a benchmark. Treat close scores as a tie.

## Paid edition

The **Prompt Eval Lab CLI** (paid edition, same creator — [Agensi listing](https://www.agensi.io/skills/prompt-eval-lab-test-prompts-pick-the-winner)) automates this method: it
generates `cases.json`, `rubric.json` and a score sheet from a prompt, lints each
variant's specification coverage with evidence quotes, validates every score 0-4 and
writes the full Markdown report with ranking, per-criterion and per-case tables,
confidence and next steps. Everything in this manual edition is enough on its own if you
prefer to do it by hand.
