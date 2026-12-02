# Example: Performance Review Synthesis for a SaaS Sales Team

**All data below is fictional.** No real person, company, or result is represented.

This example runs the [performance review synthesis workflow](../workflows/performance-review-synthesis.md) on a five-person sales team. It covers three situations HR sees every review cycle:

1. **Routine synthesis** (Reps 1, 2): organizing feedback into themes
2. **Promotion consideration** (Rep 3): mapping evidence against the next level's criteria
3. **Calibration** (Reps 4 and 5): spotting when similar results and behavior get described differently

## Setup

**Company:** a fictional B2B SaaS company
**Team:** five sellers reporting to one sales manager
**Review period:** one fiscal year

| Rep | Role | Tenure | Quota attainment |
|---|---|---|---|
| Rep 1 | Account Executive, Mid-Market | 3 years | 102% |
| Rep 2 | Account Executive, Mid-Market | 7 months | 78% |
| Rep 3 | Senior Account Executive | 4 years | 131% |
| Rep 4 | Account Executive, Mid-Market | 2 years | 108% |
| Rep 5 | Account Executive, Mid-Market | 2 years | 107% |

**Competencies used:** Pipeline & Deal Execution, Collaboration, Communication, Coaching & Leadership

**Principal AE criteria (for Rep 3):**
1. Consistently exceeds quota across multiple periods
2. Leads cross-team initiatives
3. Mentors others, with documented impact
4. Plans strategically at the account level

## Input: feedback collected

**Rep 1**
- Peer: "Reliable. Their CRM is always current, so forecasting is easy."
- Manager: "Steady. Hits the number, rarely asks for help."
- Customer Success: "Handoffs are clean and complete."

**Rep 2** *(7 months in, still ramping)*
- Peer: "Asks really good questions on calls."
- Manager: "On track for their tenure. Discovery calls are improving."
- SDR partner: "Sometimes slow to follow up on inbound leads."

**Rep 3** *(being considered for promotion to Principal AE)*
- Peer: "Closed the largest deal of the year and brought solutions engineering in early."
- Peer: "Ran a session on multi-threading deals that the team still uses."
- Manager: "Top performer. Wants to move to Principal."
- Solutions Engineer: "Great partner, but prep notes often arrive late."
- Self-review: "I've informally mentored two newer reps and built a competitive-objection doc."

**Rep 4**
- Manager: "Abrasive in deal reviews. Not always a team player."
- Peer: "Pushes back hard on discount requests. That protected margin on two deals."
- Peer: "Direct, sometimes blunt on Slack."
- Customer Success: "Good handoffs."

**Rep 5**
- Manager: "Confident and assertive. A natural leader."
- Peer: "Pushes back hard on discounting in forecast calls and protected margin."
- Peer: "Direct. Says what the rest of the team is thinking."

---

## Part 1: Routine synthesis (Reps 1 and 2)

**Prompt used:** [`prompts/group-feedback-by-theme.md`](../prompts/group-feedback-by-theme.md)

*The outputs below are samples written by following the prompt. Real output varies by tool and run.*

### Rep 1

| Theme | What the feedback says | Consistency |
|---|---|---|
| Pipeline & Deal Execution | Hits quota, keeps CRM current, forecasts easily | Consistent |
| Collaboration | Clean, complete handoffs (Customer Success) | One source |
| Communication | Rarely asks for help (manager) | One source, ambiguous |
| Coaching & Leadership | No feedback | None |

**Note for the manager:** "Rarely asks for help" can mean self-sufficient or can mean hesitant to raise problems. The feedback doesn't say which.

### Rep 2

| Theme | What the feedback says | Consistency |
|---|---|---|
| Pipeline & Deal Execution | Discovery calls improving; slow on some inbound follow-up | Mixed (different aspects) |
| Communication | Asks strong questions on calls | One source |
| Collaboration | Follow-up speed raised by SDR partner | One source |
| Coaching & Leadership | No feedback | None |

**Note for the manager:** 78% attainment at 7 months is described as "on track for tenure." Check that against your ramp plan before the review, because AI can't tell you what a fair ramp expectation is.

---

## Part 2: Promotion consideration (Rep 3)

**Goal:** Map the evidence against the Principal AE criteria. The tool doesn't recommend a promotion. It shows where the evidence is strong, partial, or missing so the manager and HR know what to look into.

**Prompt used:**

```
You are helping an HR professional prepare for a promotion discussion.
Below are (1) the criteria for the next level and (2) feedback about one
employee.

For each criterion, state:
- Evidence found (quote briefly and name the source)
- Strength of evidence: Strong, Partial, Unverified, or Missing
- What additional evidence would be needed

Rules:
- Do NOT recommend for or against promotion.
- Do NOT infer abilities that are not stated in the feedback.
- Treat self-reported claims as Unverified unless another source
  supports them.
- Note if the evidence covers only one time period.
- Use ONLY the text I provide. Quote word for word, and name the source
  of every quote.
- If evidence is missing, write "Missing" instead of guessing.

Criteria:
[PASTE LEVEL CRITERIA]

Feedback:
[PASTE FEEDBACK]
```

**Sample output:**

| Criterion | Evidence found | Strength | What's needed |
|---|---|---|---|
| Consistently exceeds quota across multiple periods | 131% this year (manager: "top performer") | **Partial** | Only one period shown. Add prior-year attainment. |
| Leads cross-team initiatives | Peer says Rep 3 ran a multi-threading session the team still uses | **Partial** | One source, and it's a team-level session, not necessarily cross-team. Clarify scope. |
| Mentors others, with documented impact | Self-review mentions informal mentoring of two reps and a competitive-objection doc | **Unverified** | Only self-reported. Ask the two reps, and check whether the doc is actually used. |
| Plans strategically at the account level | Largest deal of the year, solutions engineering engaged early | **Partial** | Shows strong deal strategy, which is different from account planning. Ask for an example account plan. |

**Also noted:** The Solutions Engineer says prep notes often arrive late. It's a single comment, but it touches collaboration, and it hasn't been looked into.

### What a human should do next

- **Don't read "Partial" as "not ready."** It means the evidence file is thin. Fill the gaps before deciding.
- **Ask the people who were mentored,** not just Rep 3.
- **Keep the decision with the manager and HR.** Promotion decisions can fall under AI employment rules in some places (see [where not to use AI in HR](../docs/where-not-to-use-ai-in-hr.md)). Use this output to organize your thinking, and don't let it drive the outcome.

---

## Part 3: Calibration (Reps 4 and 5)

**What calibration means here:** checking that similar results and behavior are evaluated by the same standard across the team. This is where inconsistency, and sometimes bias, shows up.

**Prompt used:**

```
You are helping an HR professional prepare for a calibration discussion.
Below is feedback about two employees in the same role with similar
results. For each:
1. List the specific behaviors described (not the labels).
2. List the labels or character words used (e.g., "abrasive," "natural
   leader").
3. Then compare: are similar behaviors being described with
   different labels?

Rules:
- Do NOT say whether anyone is biased. You cannot determine that from
  this data.
- Do NOT recommend ratings.
- Flag differences in language so a human can investigate.
- Use ONLY the text I provide. Quote labels and behaviors word for word,
  and name the source of each.
- If you are unsure whether something is stated, say "Not stated."

[PASTE FEEDBACK FOR BOTH EMPLOYEES, INCLUDING RESULTS]
```

**Sample output:**

| | Rep 4 (108%) | Rep 5 (107%) |
|---|---|---|
| **Behaviors described** | Pushes back hard on discounts; protected margin on two deals; direct, sometimes blunt on Slack | Pushes back hard on discounting; protected margin; says what the team is thinking |
| **Labels used** | "Abrasive," "not always a team player" (manager); "blunt" (peer) | "Confident," "assertive," "natural leader" (manager); "direct" (peer) |

**Flag:** Both reps are described as pushing back on discounts and protecting margin, with near-identical results. The behaviors match, but the manager's labels differ sharply: negative for Rep 4, positive for Rep 5. The peer comments are far closer to each other than the manager's.

### What a human should do next

- **Ask the manager for specific behaviors,** not labels. What did Rep 4 do in deal reviews that was "abrasive" and that Rep 5 didn't do?
- **Look for a pattern beyond these two.** One pair doesn't prove anything. Check whether character-based labels show up more often for certain people across the whole team or org.
- **Do the real bias analysis with HR and legal,** using proper data. This tool doesn't have demographic information and can't say whether protected characteristics play a part. It only flags a language difference worth examining.
- **Don't change a rating based on this output alone.** Use it to prompt a better conversation.

---

## What this example shows

- AI can **organize** feedback quickly. That's the easy part.
- The valuable parts are the places where the output says "one source," "unverified," or "same behavior, different label." Those are the questions a human still has to answer.
- Promotion and calibration are the highest-stakes uses in this example. They're where human judgment matters most and where legal exposure is highest.
