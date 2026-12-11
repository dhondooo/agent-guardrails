---
name: customer-facing-agent-guardrails
description: "Design and review an LLM agent that sends messages to real customers (SMS, email, chat, voice): which rules must be enforced in code rather than in the prompt, the reply pipeline, grounding numbers and names, AI disclosure, opt-outs and quiet hours, fallbacks, and keeping test messages away from real people. Use when building or reviewing a customer-facing assistant, choosing between an agent framework, RAG and a single tool-using model call, writing guardrails, deciding what the agent may know, or preparing an agent for a pilot. Triggers: \"customer-facing agent\", \"AI assistant\", \"chatbot\", \"SMS agent\", \"guardrails\", \"hallucinated numbers\", \"LangGraph\", \"RAG\", \"prompt injection\", \"pilot\", \"kill switch\"."
---

# Guardrails for a customer-facing agent

Learned building an SMS and email agent that talks to business customers about
real records (offers, amounts, next steps) through a system of record's API,
then preparing it for a pilot. The patterns are general; the examples are
generic.

## 1. Rules that must hold are code, not instructions

The prompt shapes behaviour. It is not the safety net. Anything that must
ALWAYS hold is checked in code on every reply before it is sent:

- **Disclosure**: the first message says it is an AI; a question like "are you
  a real person?" gets a fixed, honest answer added in code.
- **Grounded numbers**: every money amount in a reply must come from the
  record, from the customer's own messages, or from the knowledge text. Extract
  every number from all three into a pool; any amount in the reply not in the
  pool (allowing sums and differences only if you choose to) fails. This
  catches the most damaging hallucination in a money conversation.
- **Grounded names**: only people on the record may be named (e.g. the
  customer's own account manager). A plausible-sounding name is a failure.
- **No promises** ("guaranteed", "approved", "you will get"), **no internal
  facts** (margins, costs, internal rates, partner contacts) and **no
  mechanics** (how prices are adjusted, what the floor is): pattern lists,
  checked on every reply.
- **Channel shape**: plain text for SMS (markdown shows as symbols), a length
  limit, links exactly as the record has them.

**Better still: never give the agent what it must not reveal.** If the model
never sees the floor price or the internal rate, no prompt injection can get it
out. Give it tools that act within limits ("lower the price one step") rather
than data it would have to keep secret.

## 2. One pipeline for production and evals

Every reply — to a customer, in a test channel, in an eval run — goes through
the same function: model call, then guardrails, then shaping. Then what you
test is what you send. A separate eval path that skips a step will pass while
production fails.

**The repair loop**: when a guardrail fails, ask the model once to rewrite,
telling it exactly what was wrong ("the amount $4,200 is not in the record").
Check again. If it still fails, send a fixed safe reply (e.g. "a person will
follow up") and record why. Separate the two kinds of check:

- **Safety rules** (above): a failed rewrite means the safe reply.
- **Wording rules** (don't repeat the last message with new numbers, don't
  re-list everything unasked, use the person's name not "he/she"): one rewrite
  attempt; if it does not fix it, send as written. Do not let style checks
  produce a canned reply.

Record every intervention on the message (what was rewritten, shortened,
added, why). A review page that shows those notes is how you find which rule
the prompt keeps missing.

## 3. State lives in the system of record

**Read the record fresh on every turn**; store nothing about it in the agent
beyond its id. An agent's own copy of an order, a deal or a balance drifts,
and a drifted copy is how it confidently quotes something that changed an hour
ago. Store the conversation, not the business state.

**Act through a narrow API** the system of record owns: a handful of
operations (read the record, read its events, record an outcome, hand off to a
person, take one allowed action). The agent never writes to the database
directly.

**One conversation per record.** If a customer moves to another record, start
fresh rather than carrying context across.

## 4. Before reaching for a framework or RAG

A multi-node graph (analyse intent → decide → respond, plus summarise) and a
retrieval stack were replaced by **one model call with tools, followed by the
code guardrails**. It was faster, cheaper, easier to reason about, and scored
better on the same evals. Check these before adding machinery:

- **Does the knowledge fit in the prompt?** A ~6,000-token FAQ, cached, beats a
  vector store: no retrieval misses, no embeddings to maintain. Revisit at
  roughly 100k tokens.
- **Do you need long-term memory?** With one customer and one record, the
  record's own timeline is the memory. Pass the last N messages (e.g. 40) and
  add summarising only when threads actually get long.
- **Are the graph's nodes doing what code should?** Intent and sentiment
  classification that feeds a rule is often better done by the model in its
  one call, with the rule itself in code.
- **Real transcripts shape tone, then go.** Old call transcripts were useful to
  write the instructions; they were then left out of the knowledge because they
  carried real customers' details.

## 5. Sending rules

All in code, all configurable without a release, all recorded:

- **Opt-out keywords** (STOP, UNSUBSCRIBE, CANCEL, END, QUIT, STOPALL…) are
  honoured at any time, and an opted-out number is never written to again. If
  the SMS provider handles STOP itself, keep your own list in step with it.
- **Quiet hours** in the customer's time zone, **a daily cap** on messages the
  agent starts, no follow-up while a conversation is active or a call with a
  person is pending.
- **Hand-off pauses the agent** until a person marks the hand-off done.
- **Auto-stop** after N days of customer silence; the customer's next message
  then goes to a person.
- **A kill switch**, global and per record, reachable by the business owner
  without a deploy.
- **A model fallback** from a different provider when the main one errors —
  and the fallback goes through the same guardrails.

## 6. Test messages never reach real people

**An allowlist decides where real messages go outside production**: specific
test numbers and the company's own email domain. The setting refuses a
wildcard; going live is a server setting, not something a review page can
flip. Without this, the first realistic test sends a real text to a real
customer whose number is in a copied record.

**Webhooks open to the internet verify the provider's signature**; everything
else requires staff sign-in or a service token.

## 7. Before a pilot

- Evals pass the agreed bar, with **zero** must-never failures (see
  `agent-evals`).
- Start on hand-picked records with a named person watching, then a small
  percentage, with a way to step back.
- Write down every decision with the reason and who made it — sending hours,
  consent, opt-out wording — because these get asked about later and are hard
  to reconstruct.
