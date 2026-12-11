# agent-guardrails

What I learned taking a customer-facing AI assistant from a prototype (agent
graph, vector store, rules in the prompt) to a build for a pilot that texts and emails
real customers (one model call with tools, rules in code, an eval suite that picked
the model).

| Skill | Use it when |
|---|---|
| `customer-facing-agent-guardrails` | Designing or reviewing an agent that sends messages to real people: what goes in code, the reply pipeline, grounding, sending rules, keeping tests away from real customers, framework vs one call, RAG vs the whole prompt |
| `agent-evals` | Building the scenario suite: gates, mechanical checks, a cross-family judge, dry runs, repeated runs, comparing models and vendor platforms fairly |

## Install

```
/plugin marketplace add dhondooo/agent-guardrails
/plugin install agent-guardrails@dhondooo-agent-guardrails
```

Also listed in the [dhondooo/skills](https://github.com/dhondooo/skills) catalogue, which installs any of my plugins from one place.

## Support

Free to use. If it helped and you feel like saying thanks, there's a
[Patreon](https://patreon.com/dhondooo). Entirely optional.

## Licence

MIT
