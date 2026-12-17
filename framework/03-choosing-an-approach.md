# 3. Choosing an approach

Start with the simplest approach that could meet the requirement. Add complexity only when a test shows you need it.

## What each approach is for

| Approach | Use it when | Don't use it to |
|---|---|---|
| **Plain code** | The rules are known and fixed | Understand free text |
| **Prompt only** | Everything needed fits in the request | Answer from private or changing data |
| **RAG** (retrieve documents, then answer) | Answers live in documents that change | Fetch live values such as a balance |
| **Tools** (the model calls an API) | You need live data or an action | Search thousands of documents by meaning |
| **Workflow** (fixed steps, model inside some) | The steps are known in advance | Handle cases where each step depends on the last |
| **Agent** (the model picks the next step) | The path changes from case to case | Run a process you could draw as a flowchart |
| **Fine-tuning** | You need a consistent style, format or narrow skill, and have good examples | Add facts that change |

## A quick decision path

```mermaid
flowchart TD
    A["New task"] --> B{"Can fixed rules solve it?"}
    B -- Yes --> C["Plain code"]
    B -- No --> D{"Needs private or live data?"}
    D -- No --> E["Prompt only"]
    D -- Yes --> F{"Where is the answer?"}
    F -- "In documents" --> G["RAG"]
    F -- "In a system" --> H["Tools"]
    G --> I{"Are the steps known in advance?"}
    H --> I
    I -- Yes --> J["Workflow"]
    I -- No --> K["Agent with limits"]
```

Fine-tuning is not on the path because it solves a different problem. Consider it after prompting and retrieval are working, when a test shows a gap in style, format or cost.

Most real systems are a mix: a fixed workflow with one or two steps where a model decides.

## Choosing a model

1. Write 50 to 200 real test cases first.
2. Run a strong model. This tells you whether the task is possible.
3. Run cheaper models on the same cases.
4. Pick the cheapest one that passes your quality bar.
5. Use a larger model only for the cases that need it, if a test shows you can tell them apart.

Compare **cost per completed task**, not cost per token. A cheap model that needs three retries and a human fix is not cheap.

## Provider API or self-hosted?

| Factor | Provider API | Self-hosted open model |
|---|---|---|
| Time to start | Days | Weeks or more |
| Data | Leaves your network, under contract terms | Can stay inside |
| Cost | Grows with use | Mostly fixed, so it needs steady high use |
| Control | Provider sets limits and retires versions | You choose versions and speed |
| Work for your team | Low | GPUs, scaling, upgrades and on-call |

A middle option is a model served inside your own cloud account. Start with an API unless data rules, volume or speed clearly rule it out.

**Plan for change:** pin the model version, keep a tested fallback, and re-run your test set before every upgrade.

## Limits every agent needs

| Limit | Why |
|---|---|
| Maximum steps | Stops loops |
| Time limit | Protects the user and downstream systems |
| Token or money budget | Caps the cost of one bad run |
| Allowed tools for this task | Limits the damage a wrong choice can do |
| A clear way to hand off to a person | Gives it a safe way to fail |
