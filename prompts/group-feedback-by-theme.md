# Prompt: Group Feedback by Theme

Organizes scattered performance feedback into competency themes so a manager can see patterns. It does not rate anyone.

Used in: [Performance review feedback synthesis](../workflows/performance-review-synthesis.md), Step 1.

## Before you use it

- Remove names and identifying details unless your company's AI policy allows otherwise.
- Have your competency framework or role expectations ready.

## The prompt

Copy everything in the box below. Replace the two bracketed parts.

```
You are helping an HR professional organize performance feedback.
Below are feedback comments about one employee. Group them into themes
that match these competencies: [PASTE COMPETENCIES].

For each theme, list:
- the supporting comments (quoted briefly)
- whether the feedback is consistent or mixed

Rules:
- Do not rate the employee.
- Use ONLY the text I provide. Do not add outside knowledge or assumptions.
- Quote comments word for word. Never reword a quote.
- Label every comment with its source (for example: Peer 1, Manager).
- If something is unclear or missing, write "Not stated" instead of guessing.
- If a theme has only one source, say so.
- Put any comment that doesn't fit a competency under "Other."

Feedback:
[PASTE FEEDBACK]
```

## Check the output

- Does every quote really appear in the source feedback?
- Did anything get put under the wrong theme?
- Is "mixed" used where the comments truly disagree?

## Known limits

- It can paraphrase too loosely. Always compare against the original comments.
- It organizes feedback. It can't tell you whether the feedback is fair or accurate. That's a human job (see Step 2 of the workflow).
