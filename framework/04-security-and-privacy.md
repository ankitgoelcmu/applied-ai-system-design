# 4. Security and privacy

One rule covers most of this page: **the model can suggest, but code must decide.** A prompt is not a security control, because a model can be talked out of it.

## Five questions to answer in every design

| Question | A good answer includes |
|---|---|
| Who is asking? | Company sign-in. Identity comes from the session, never from the chat text |
| What can they see? | Permissions applied **before** data reaches the model |
| What can they do? | Each tool checks authorization on its own side |
| Where does the data go? | Region, provider, retention, and whether it is used for training |
| Can we show what happened? | A log of who asked, what was read, what was done and who approved |

## Where the checks sit

```mermaid
flowchart LR
    U["User"] --> ID["Sign-in"]
    ID --> O["Orchestrator"]
    O --> M["Model"]
    M -- "proposes an action" --> P{"Policy check in code"}
    P -- allowed --> T["Tool or data"]
    P -- "needs approval" --> H["Person"]
    P -- denied --> O
    H -- approved --> T
    T --> O
    O --> L["Audit log"]
```

The model never holds credentials. It asks, and the code outside it decides.

## Prompt injection

Prompt injection is text that tries to give the model new instructions. It can come from the user, or be hidden in a document, email, web page or tool result.

No filter catches all of it. Design so that a fooled model can't do much harm:

| Layer | What it does |
|---|---|
| Least privilege | The agent has only the tools and data this task needs |
| Policy check outside the model | A bad request is refused even if the model believes it |
| Human approval | Required for actions that are costly or hard to undo |
| Separate trusted and untrusted text | Tool results are labelled as data, not instructions |
| Detection | Flags suspicious text. Useful, but not enough on its own |
| Limits on where data can go | Stops a fooled agent from sending data outside |

The riskiest mix is **private data, untrusted text and a way to send data out**, all in one agent. Remove at least one if you can.

## Keeping customers apart

In a product with many customers (tenants), take the tenant ID from the signed-in session. Enforce it in every place data lives:

- Database rows
- Search index
- Files
- **Caches**, which are easy to forget
- Logs and test datasets

## Personal data

- Collect only what the task needs.
- Remove or mask it before logging.
- Set a retention period and delete on schedule.
- Make sure a deletion request also reaches indexes, caches and test sets.

## Know when to bring in a specialist

You are not the lawyer or the compliance lead. Say who you would involve and what you would ask:

> "I'd bring in the privacy team before we index HR files. I'd ask which document types are off limits and how long we can keep chat history."
