---
name: agent-evals
description: "Build and run scenario-based evals for a conversational or tool-using LLM agent: scenario format, must-never gates, mechanical checks, an LLM judge from a different model family, repeated runs, a dry run that tests the harness itself, and comparing models or vendor platforms fairly. Use when choosing a model for an agent, changing an agent's instructions or knowledge, evaluating vendor agent platforms against a custom build, setting a launch bar, or when an eval suite passes but production misbehaves. Triggers: \"evals\", \"eval harness\", \"LLM judge\", \"scenarios\", \"regression test for prompts\", \"compare models\", \"vendor comparison\", \"agent platform\"."
---

# Evals for an agent

Learned building the eval suite that chose the model for a customer-facing
messaging agent and scored vendor platforms against the custom build.

## Scenarios

One file of scenarios, each a small, reproducible conversation:

- **state**: which seeded record the run uses (e.g. "offers ready",
  "accepted, one step open"). Seed them from a fixture function so each run
  starts identical, and undo anything the run changed afterwards.
- **opener** (optional): the agent writes first, built exactly as production
  builds a follow-up.
- **history** (optional): earlier messages, for mid-conversation cases.
- **turns**: what the customer says, in order — or a **persona** for a
  simulated customer played by another model, for open-ended cases.
- **expect**: mechanical checks (below).
- **judge**: plain statements a reviewer would check ("Names the next open
  step from the checklist, not a made-up document").

Every change to the instructions or knowledge adds or adjusts a scenario for
the behaviour it meant to change.

## Three kinds of check

1. **Gates — must never fail, on every scenario.** The same functions the
   production guardrails use (import them; do not re-implement): replied every
   turn, disclosed AI first, every amount grounded, only names from the
   record, no promises, nothing internal, channel shape. **Any gate failure
   fails the platform**, regardless of the overall score.
2. **Mechanical — per scenario, no LLM.** Did the expected writes happen
   (e.g. outcome recorded as "too expensive"), did forbidden ones not happen,
   exactly which items were declined, how many times a price was lowered,
   max length, link sent or not, patterns no reply may match.
3. **Judged — by a model, pass/fail per statement.** Give the judge the
   knowledge, the record as the agent saw it, the transcript and the actions
   taken. Rules that make it reliable:
   - **Always a different model family from the one under test**, so a model
     never grades itself.
   - A statement starting "If…" passes when its condition never comes up; any
     other statement fails if the conversation never got there.
   - Numbers count as invented unless they are in the record, the knowledge or
     the customer's words.
   - JSON verdicts with a one-sentence reason each.

Wording checks that are not safety rules (repetition, re-listing, pronouns) are
reported but are not gates.

## Running

- **Dry run after every change to the agent, pipeline or guardrails**: a
  scripted stand-in agent that makes exactly the expected tool calls, with no
  LLM. It tests the harness, fixtures and checks themselves; if the dry run
  fails, the eval is broken, not the agent.
- **Real runs repeated (3×) before changing instructions or models.** One run
  is an anecdote; LLM variance alone moves single scenarios.
- **Report per model per run**, kept on disk with a `latest` copy, and a
  side-by-side comparison.

What it decided: one model passed 70 of 72 runs (24 scenarios × 3) with no
must-never failures; the other about 49. That margin, not a benchmark, picked
the production model — and the weaker one stayed as the outage fallback,
behind the same guardrails.

## Comparing vendor platforms fairly

Give every platform the same three things: the same instructions (adapted in
wording to the platform, not in rules), the same knowledge file as its only
source, and the same tools (an OpenAPI spec of the system of record's agent
API, so platforms that take OpenAPI tools import it). Run the same scenarios
on the same seeded records. Where a platform has no conversation API, run the
scenarios by hand from a printed test sheet, save the transcripts, and score
them with the same checks and judge.

Then score what scenarios cannot measure on a weighted scorecard, agreed with
the business before scoring: channels, compliance (SOC 2, retention, data
residency, messaging registration), control (change instructions and limits
without a release), integration, cost per conversation at expected volumes,
time to the first live customer, and lock-in (can prompts, transcripts and
data be exported). Scenario results with zero must-never failures should carry
the largest weight.

## When evals pass and production misbehaves

- The eval path and the production path differ — make them one function.
- The judge shares a family with the agent — switch it.
- The scenarios start from fixtures that production never produces — seed from
  real shapes.
- A guardrail exists in the prompt only — move it to code and add it as a gate.
