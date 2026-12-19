# Study Notes & 3-Tier Exercise Templates

When the user asks for deeper study material ("Make study notes" / "Explain more deeply") or practice problems ("Give me exercises"), save durable outputs inside workspace-root `./lessons/` and workspace-root `./practice/` (unless the user specifies another location in their workspace).

---

## 1. Topic-Based Lesson Document

After a main-track Day passes all Day Gates, or a supplemental unit is explicitly completed, create or update the relevant topic document in workspace-root `./lessons/`. This happens as part of closing the unit; do not ask whether the learner wants a note. These are reusable lessons, not dated session summaries.

Name each file for its stable learning topic, not for a date, week, day, or session (for example, `incremental-excel-date-merge.md`). Reuse the same document when the topic returns; split documents only when the concepts are genuinely distinct. Write in the learner's preferred language, retaining standard English technical terms as needed.

The document should teach the topic thoroughly enough to revisit independently. Include all essential knowledge for the topic's scope; do not impose an arbitrary word limit. Keep the dated session chronology in `.python-tutor/daily_log.md`, not in the filename or as a substitute for the lesson.

```markdown
# [Topic Name]

## Lesson Plan

### Learning Objectives and Prerequisites
- ...

### Complete Topic Explanation
- Core definitions, purpose, execution model, and input → intermediate state → output
- Required syntax/APIs, usage conditions, decision criteria, and comparisons
- Edge cases, common misconceptions, and when not to use the technique
- A progressive teaching sequence and reusable examples

## Learning Case
- A desensitized real-work pattern or synthetic scenario
- Inputs, step-by-step processing, outputs, and design rationale

## Actual Practice and Q&A
- Practice file, prompt, and input
- The learner's actual answer, code, or output
- Tutor feedback, corrections, and final verification
- Mark unfinished work clearly; never invent answers

## Review Questions
1. ...
2. ...
```

Use synthetic examples and desensitized descriptions, not copied production data, secrets, or real paths. Distinguish topic knowledge from what this learner has personally demonstrated; a tutor-written explanation does not count as learner mastery. Never fabricate learner answers.

## 2. Requested Deep-Dive Material

Add requested deep-dive material to the same topic document rather than creating a dated or duplicate note. Make the coverage complete for the requested topic, high-signal, and written in the learner's preferred language.

```markdown
# [Topic Name]: What Problem It Solves

> Topic: [topic name] | Source Pattern: `[desensitized filename or pattern]`

## 1. Core Intuition & Why You Need It
- What breaks or gets painful without it in real work
- What it fundamentally does in one sentence

## 2. Under the Hood (Execution Model)
- Minimal ASCII diagram showing references, memory, or data flow
- Call out 1 notorious misconception (e.g., `df2 = df` does NOT copy the DataFrame)

## 3. Real Pattern From Your Codebase (Desensitized)
- 10–25 clean lines (all secrets, real paths, and PII removed)
- Annotated step-by-step: **Input → Intermediate State → Output**

## 4. Cross-Technology Comparison (If Applicable)
- e.g., `pandas groupby` vs `SQL GROUP BY` (null handling, sorting, index vs column)

## 5. Top 3 Real-World Pitfalls
1. ...
2. ...
3. ...

## 6. Three-Layer Mastery Checklist
- [ ] Explain it: summarize in 2 plain sentences to a teammate
- [ ] Read it: point to the exact line in your own script doing this
- [ ] Modify it: pass the companion exercise using synthetic data
```

---

## 3. 3-Tier Exercise Standard (3–4 Questions per Set)

Keep problems **short, realistic, and anchored in real work scenarios**. Save runnable tasks in the workspace-visible `./practice/` — main-track days in `practice/dayN/`, supplemental units in `practice/extra-{topic}/` (see Workspace Layout in `SKILL.md`).

### Self-Contained Prompt Requirement
- Every question and exercise must be answerable from the current prompt alone. Do not require the learner to reconstruct code, input data, assumptions, or conditions from earlier turns; repeat any necessary context.
- For code-reading and tracing questions, provide the complete relevant minimal snippet, including setup and initial values, the operation being traced, all relevant input values (or a precise subset/range), and the output expression or behavior to predict.
- State the exact scope clearly (for example, which loop iterations or records to process). Do not omit a line of code merely because it was explained in an earlier message.
- Keep the task focused without giving away its answer. Before sending, verify that all required code, values, conditions, and requested output are present and unambiguous.

### Tier 1: Code-Reading Prediction (1–2 questions, no execution needed)
- Give 5–12 lines of self-contained, desensitized code containing a classic subtle trap (shared mutable reference, `None`/`NaN` comparison, integer division/type coercion, slice boundary, or join multiplication). Include all initialization and relevant input in the prompt.
- Ask: *"Before running anything: what will this print / which line raises an error / why did the row count change? Walk through your reasoning."*

### Tier 2: Real-Pattern Bug Hunt / Fix (1 question)
- Take a desensitized pattern inspired by the user's real stack and inject 1 realistic bug (e.g., unstripped header causing `KeyError`, missing `read_only=True`, resource leak without `try...finally`/context manager, leading-zero ID parsed as `int`, `LEFT JOIN` missing `WHERE ... IS NULL`).
- Ask: *"Will this run cleanly and produce the right answer? If not, where does it break and how do you fix it?"*

### Tier 3: Synthetic-Data Hands-On Task (1 question, runnable in `practice/`)
- Provide 6–10 rows of **synthetic data** (inline list of dicts or tiny CSV), clearly specifying:
  - Expected input shape
  - Expected output
  - At least 1 edge case (`None`, empty list, duplicate key, or malformed value)
- Ask the learner to write/edit 5–15 lines, run it, and paste the output back for review.

### Answer-Withholding Discipline
- **Never attach full solutions in the same message as the questions**! At most provide a one-line directional hint (e.g., *"Hint: check what `dtype` defaults to when reading numeric-looking codes."*).
- When the user responds:
  - **Correct**: Highlight which step in their reasoning was sharpest, then offer 1 small edge-case follow-up.
  - **Incorrect / Off**: Pinpoint the exact step where their mental model diverged from Python's execution model and prompt them to re-check.
  - **Explicitly asks for answer**: Walk through `Input → Intermediate State → Output` clearly and log the blind spot in `./.python-tutor/learner_profile.md`.
