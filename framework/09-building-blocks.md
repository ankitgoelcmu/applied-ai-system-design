# 9. Building blocks

Most enterprise AI systems use the same parts in different combinations. Know what each one is for, and leave out the ones you don't need.

## How they fit together

```mermaid
flowchart LR
    U["User"] --> AG["App and sign-in"]
    AG --> OR["Orchestrator"]
    OR --> CB["Context builder"]
    CB --> MG["Model gateway"]
    MG --> M["Models"]
    OR --> RS["Retrieval service"]
    OR --> PC{"Policy check"}
    PC --> TG["Tool gateway"]
    PC --> HQ["Human review queue"]
    TG --> SY["Business systems"]
    OR --> OC["Output checks"]
    OC --> U
    OR -.-> TR["Traces and feedback"]
    TR -.-> EV["Evaluation"]
    EV -.-> OR
```

Solid lines are the live request. Dotted lines are the improvement loop, which runs in the background.

## What each block does

| Block | Job | Design decision to explain | If it fails |
|---|---|---|---|
| **Orchestrator** | Runs the steps, holds state, applies limits | Where state is stored, so a restart can continue | Resume from the last saved step |
| **Context builder** | Chooses what the model sees, within a token budget | What is dropped first when space runs out | Use a smaller, fixed context |
| **Model gateway** | One place for model keys, quotas, fallback and cost tracking | Which model is the fallback, and how it was tested | It is a single point of failure, so run several copies |
| **Router** | Sends each request to a suitable model or flow | How wrong routing is detected | Send everything to the stronger model |
| **Retrieval service** | Finds passages this user may read | Where the permission filter runs | Decline, or show plain search results |
| **Tool gateway** | Adds identity, checks inputs, calls systems | Which fields the model may never supply | Stop changes. Reads may continue |
| **Policy check** | Allows, denies or asks for approval | Which rules are in code | **Deny.** Never act without it |
| **Output checks** | Validates format, sources and numbers | What blocks an answer and what only raises a flag | Block for high-risk answers |
| **Caches** | Reuses prompts, results or answers | What is in the cache key: user, permissions, version | Run without it, more slowly |
| **Human review queue** | Handles risky and unclear cases | Who staffs it, and how fast they respond | Requests wait. They are not approved by default |
| **Traces and feedback** | Records each step, cost and outcome | What is masked, and how long it is kept | Continue for reads. Stop actions that need an audit record |
| **Evaluation** | Tests each change before release | What blocks a release | Don't release |

## Three kinds of cache

| Cache | Reuses | Main risk |
|---|---|---|
| Prompt cache (at the provider) | Processing of a repeated prompt prefix | Savings vanish if changing text comes first |
| Exact-match cache | The answer to the same question | Showing one user's private answer to another |
| Semantic cache | The answer to a **similar** question | "Similar" questions with different answers, such as 2024 and 2025 |

Start with the prompt cache. It doesn't change the answers. Be careful with semantic caching for anything personal, numeric or dated.

## Which case uses what

| Block | [1. Knowledge](../case-studies/01-enterprise-rag-assistant.md) | [2. Live tools](../case-studies/02-live-tools-assistant.md) | [3. Finance](../case-studies/03-financial-research-assistant.md) | [4. Retail](../case-studies/04-retail-service-agent.md) | [5. Security](../case-studies/05-soc-investigation-agent.md) |
|---|---|---|---|---|---|
| Retrieval service | **Core** | | **Core** | Yes | Past cases |
| Tool gateway | | **Core** | Data queries | **Core** | Read-only |
| Policy check | Document access | **Core** | Information barriers | **Core** | **Core** |
| Output checks | Sources | Final record | **Numbers** | Refund status | Evidence links |
| Human review queue | | Manager approval | Filing errors | Larger refunds | **Core** |

## Build in this order

1. One model, one prompt, traces and a small test set
2. Retrieval or tools, whichever the task needs
3. Policy checks, before any private data or actions go live
4. Human review, before any automatic decision
5. Router, caches and a second model, when cost or load justifies them

Say what you would **not** build yet. "I'd leave out routing until we have traffic data" shows judgment.
