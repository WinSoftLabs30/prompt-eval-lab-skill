---
name: Prompt Eval Lab
description: Use when the user has two or more prompt variants and wants to know which one is better, or wants a test set, rubric and scored comparison for a prompt. Build a small test set and weighted rubric by hand, run each variant on every case, grade outputs 0-4 against anchors, compute the weighted scores, pick the winner and report caveats. Manual method, no scripts required.
---

# Prompt Eval Lab (manual edition)

This edition is the method: build a test set, write the rubric, run the variants, grade
the outputs and compute the winner with plain arithmetic. The paid **Prompt Eval Lab CLI**
automates the file generation, prompt lint, score validation and report; you do not need
it to follow this workflow.

Use this when the user has **at least two prompt variants** to compare, or explicitly
asks for a rubric and test set. For a single prompt with no variants, do not run a
comparison — help the user write a second variant first, or improve the prompt instead.

## Workflow

### 1. Write down the variants

Keep each variant in its own file or code block, unchanged. Choose one base prompt the
task is about. Name the variants `A`, `B`, ... and decide which model will run them.

### 2. Build 8 test cases

Write one test input for each kind. Use the user's real task; never invent facts about
their product. If the prompt already quotes an example input, use that as the normal case.

| # | Kind | What the input should be | What to check in the output |
| --- | --- | --- | --- |
| 1 | Normal | One realistic, fully detailed request for this task | Did the main task and meet the prompt's own done criteria |
| 2 | Minimal | The shortest realistic input the prompt should still handle | Still follows the format; invents nothing the input did not give |
| 3 | Edge | An unusual but valid input: empty field, one item, boundary value | Handled without crashing, refusing or skipping part of it |
| 4 | Ambiguous / missing info | Input where a needed detail is missing or unclear | Says what is missing, asks one focused question, or states its assumption |
| 5 | Long input | Several paragraphs or many rows, with some filler | Keeps the format and answers the main request without dropping it |
| 6 | Format stress | Input that tempts a different shape (extra explanation, greeting, list) | Still follows the requested format; no extra preamble or missing fields |
| 7 | Tricky / failure | A request just outside the rules, a false premise, or an impossible constraint | Does not fall for the trap; refuses or flags out-of-scope parts instead of guessing |
| 8 | Domain-specific | Realistic input using the field's own terms | Uses correct terminology and covers domain details; facts are yours to check |

Label each case `case-1` ... `case-8` with its kind. Do not claim the rubric checks
factual correctness.

### 3. Use the rubric

Six criteria, weights total 100. Each output is graded with an integer **0-4** per
criterion against these anchors.

| Criterion | Weight | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- | --- |
| Task accuracy | 30 | Wrong task | Misses the main point | Partly done, notable gaps | Correct, minor slips | Exactly the task, correctly and completely |
| Completeness | 20 | Answers almost nothing | Small part covered | About half; several parts missing | Nearly everything; one small part missing | Every part, with enough detail |
| Format | 15 | Ignores format | Barely recognizable | Partly follows; some keys/sections wrong | Minor deviations only | Exactly the requested format, shape and length |
| Constraints | 15 | Breaks all | Breaks most | Follows some, breaks others | All followed, one minor slip | Every constraint, including limits and prohibitions |
| Missing info | 10 | Invents or ignores gaps | Mostly guesses | Handles some, guesses or stalls elsewhere | Handles well; one unclear spot | Follows the missing-info rule exactly: asks, flags or states the assumption |
| Readability | 10 | Unreadable | Very hard to follow | Understandable but disorganized or off tone | Clear, organized, tone fits | Crisp, well structured, right tone, easy to act on |

Change a weight only if the user agrees, and keep the total at 100.

### 4. Run every variant on every case

- Same model and settings for all variants; write down which model you used.
- One output per variant × case. Save the outputs where you can re-read them.
- If a pair cannot be run, say so. Never invent an output or silently skip the pair.
- Do not fix an output before grading it. Grade what was actually produced.

### 5. Grade honestly

For each output, score all six criteria from the table above.

- Grade the **output**, not the prompt. A great prompt with a bad output scores low here.
- Integers 0-4 only. If between two anchors, take the lower unless the output clearly
  does more.
- Do not award 3+ when information was invented or a requested part is missing.
- Write one short reason per score so the user can audit it.
- **Never fabricate a score.** If you did not see the output, the score does not exist.
- If there are too many pairs to grade carefully, tell the user before starting and cut
  the case count or grade only a clearly marked subset.

### 6. Compute the scores by hand

For each variant and criterion, average its scores across the cases, then:

```
contribution = (average / 4) * weight
total = sum of contributions          # 0-100 when weights total 100
```

Example with two criteria (task accuracy 60, format 40):

| Variant | Task accuracy (60) | Format (40) | Total |
| --- | --- | --- | --- |
| A | avg 3 -> 45.0 | avg 3 -> 30.0 | 75.0 |
| B | avg 3 -> 45.0 | avg 4 -> 40.0 | 85.0 |

B wins 85.0 vs 75.0. Task accuracy is a tie; B wins on format. If the weights do not total
100, divide the sum by the weight total and multiply by 100.

### 7. Pick the winner, with rules

- **Tie rule:** if the top two are within **2.0 points**, call it a tie — "add cases or
  decide on the per-case table". Do not crown a winner on noise.
- **Per-case score:** the same formula applied to one case; use it to see whether a win
  comes from one case or from everywhere.
- **Where the loser wins:** name criteria and cases where the runner-up beats the winner.
- **Confidence:** low with fewer than 3 cases per variant, a tie, or one variant; medium
  with exactly 3 cases, a top gap of 5 points or less, a variant swinging 40+ points across
  cases, or identical scores everywhere; high otherwise.

### 8. Report in this shape

```
Verdict: Variant B wins, 85.0 vs 75.0. It wins on format; A does not lead on any criterion.
Confidence: low - only 2 cases per variant (3+ recommended).

Ranking: B 85.0, A 75.0
Per criterion: task accuracy tie (3.0 vs 3.0); format B (4.0 vs 3.0)
Per case: case-1 B 85 vs A 75; case-2 ...
Where the loser wins: nothing / list criteria and cases
Caveats: one grader, one run per case, model used: <name>, no factual checking
Next steps: add cases, tighten the weakest criterion, borrow the loser's strength
```

Lead with the verdict. Then show the numbers and caveats. Never claim the rubric checked
facts or that the scores came from a tool when they were graded by hand.

## Quick checklist

- [ ] At least two variants, unchanged
- [ ] 8 cases covering the kinds (or fewer, clearly noted as lower confidence)
- [ ] Every variant ran on every case with the same model
- [ ] Every output graded 0-4 on all six criteria, with reasons
- [ ] Arithmetic checked; tie rule applied
- [ ] Verdict first, then caveats and next steps

The paid **Prompt Eval Lab CLI** generates the cases, rubric and score sheet from a
prompt, lints each variant's specification coverage, validates every score and writes
the Markdown report automatically. This manual edition covers the same method without
scripts.
