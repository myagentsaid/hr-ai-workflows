# Workflow: Performance Review Feedback Synthesis

## Goal

Help a manager turn scattered feedback (peer comments, project notes, self-review) into a clear **draft** summary they can edit and own. The manager writes the final review and decides the rating. AI only organizes the inputs.

## When to use it

- Review season, when managers are overwhelmed by raw feedback
- When feedback is long, repetitive, or inconsistent in tone

## When NOT to use it

- To decide or suggest a performance rating
- With real employee data, unless your company's AI policy explicitly allows it
- For a performance improvement plan (PIP), termination, or any legal-risk situation
- To make or drive a promotion decision. Using AI to organize evidence against criteria is different from using it to decide, and promotion is named in several AI employment laws. See [where not to use AI in HR](../docs/where-not-to-use-ai-in-hr.md).

## Inputs

- Self-review (fictional example in `examples/`)
- 3 to 5 pieces of peer feedback
- The role's expectations or competency framework
- Goals set for the review period

Remove names and identifying details before pasting anything into an AI tool, unless your policy allows otherwise.

## Steps

### Step 1: Group the feedback by theme

**Prompt:**

```
You are helping an HR professional organize performance feedback.
Below are feedback comments about one employee. Group them into themes
that match these competencies: [paste competencies].

For each theme, list:
- the supporting comments (quoted briefly)
- whether feedback is consistent or mixed

Rules:
- Do not rate the employee.
- Use ONLY the text I provide. Do not add outside knowledge or assumptions.
- Quote comments word for word. Never reword a quote.
- Label every comment with its source (for example: Peer 1, Manager).
- If something is unclear or missing, write "Not stated" instead of guessing.
- If a theme has only one source, say so.

Feedback:
[paste feedback]
```

### Step 2: Check for bias and vague language

**Prompt:**

```
Review the grouped feedback below. Flag:
- vague or unsupported claims (e.g., "not a team player" with no example)
- personality-based language instead of behavior-based language
- anything that appears to describe identity rather than work

For each flag, suggest a more specific, behavior-based question the
manager could ask to clarify.

Rules:
- Base every flag on a specific phrase quoted from the text below.
- If you cannot point to a quote, do not flag it.
- Do not add any facts that are not in the text.

[paste Step 1 output]
```

### Step 3: Draft the summary for the manager

**Prompt:**

```
Using only the feedback themes below, draft a one-page summary with:
1. Strengths (with specific examples)
2. Growth areas (with specific examples)
3. Questions for the manager to consider before writing the final review

Use neutral, professional language. Do not include a rating or
recommendation about pay or promotion.

Rules:
- Use only the themes and quotes in the text below.
- Do not add examples, achievements, or details that are not in the text.
- If a section has too little evidence, write "Not enough evidence."

[paste reviewed themes]
```

## Reducing made-up content

AI tools sometimes state things that aren't in your source material. The rules in each prompt above lower that risk, but they don't remove it. Always verify.

**Check after every step:**
1. **Quotes:** Search your original feedback for each quoted phrase. It should appear word for word.
2. **Sources:** Every claim should name who said it. If one doesn't, ask the AI where it came from.
3. **Counts:** The number of comments in the output should match the number you pasted in.
4. **Gaps:** "Not stated" and "Not enough evidence" are correct answers. Don't push the AI to fill them in.

**Optional second pass.** After a step, you can ask the AI to check its own work:

```
List every statement in your answer that is NOT directly supported by a
quote from the text I gave you. If every statement is supported, say so.
```

This can catch some problems, but it is not a guarantee. A person still has to check.

## Human checkpoints

| After step | Who reviews | What they check |
|---|---|---|
| 1 | HR or manager | Do the themes match what the comments actually say? Does every quote appear word for word in the original? |
| 2 | HR | Is every flag tied to a real quote? Anything missed? |
| 3 | Manager | Is it accurate, supported by the source, fair, and in the manager's own voice? |

Nothing goes to the employee until the manager has rewritten and approved it.

## Risks

- **Hallucination:** AI may add details that were never in the feedback. Always compare to the source.
- **Bias:** AI can echo biased language from the input. Step 2 helps but doesn't replace human judgment.
- **Privacy:** Employee data is sensitive. Follow your company's policy.
- **Over-reliance:** If managers paste the draft in unchanged, the process has failed.

## Variations

- Run the same workflow on self-reviews to help employees organize their own accomplishments.
- Add a calibration step where HR compares themes across a team (anonymized) to spot inconsistent standards.
- Add a promotion evidence map that shows where evidence is strong, partial, or missing for the next level's criteria.

Both variations are demonstrated in the [worked example](../examples/performance-review-synthesis-example.md).

## Status

First draft. Examples use fictional data only. Feedback welcome.
