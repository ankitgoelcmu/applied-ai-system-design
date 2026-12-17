# Case 4: Retail customer service assistant

> **The question.** "We're an online retailer. We want an AI assistant that answers product questions, checks order status and handles refunds. It also has to survive Black Friday. How would you design it?"

**Domain:** Retail · **The hard part:** moving money once, and only once

## Headline

> "I'd build one assistant with three tools, because the three jobs carry different risks. Product questions are public, so I'd use RAG. Order status is private, so it's a live lookup limited to this customer. Refunds move money, so the model only collects the details. Code decides, and larger refunds go to a person."

Say this first, then ask your discovery questions.

## 1. Discovery

| Ask | Assumed answer | What it changes |
|---|---|---|
| What share of contacts is each type? | Order status 45%, returns 25%, product questions 15%, other 15% | Ship order status first |
| Are customers always signed in? | 80% are. The rest are guests | A second way to verify identity |
| What are the return rules? | 30 days, with exceptions by product | Rules go in code |
| Who can approve refunds today? | Agents up to $100, a supervisor above | Same limits for the AI |
| How bad is return fraud? | A known problem | Fraud check before refunds |
| What happens on Black Friday? | 8 times normal volume | Capacity and a fallback mode |

## 2. Scope and size

**In scope:** product questions, order status, returns, and refunds up to $100. **Out of scope:** payment disputes and legal complaints.

| Item | Arithmetic | Result |
|---|---|---|
| Contacts per month | 1M orders × 12% | 120,000 |
| Contacts per day | 120,000 ÷ 30 | 4,000 |
| Black Friday | 4,000 × 8 | 32,000 per day |
| Arrival rate that day | 32,000 ÷ 12 hours | About 0.74 per second |
| Chats open at once | 0.74 × 480 seconds each | About 355 |
| Busiest hour (assume 2×) | 355 × 2 | About 710 |

## 3. Requirements

**Functional**

- Answer product questions from the catalog, manuals and policies
- Show live order status
- Check return eligibility, and refund up to $100
- Pass larger or unusual refunds to a person
- Hand off at any point, with the conversation and a summary

**Non-functional**

| Area | Target |
|---|---|
| Load | 4,000 chats a day, about 710 at once on Black Friday |
| Speed | First words within 3 seconds for 95% of replies |
| Money | No duplicate refunds, and none without confirmation |
| Privacy | Customers see only their own orders |
| Availability | Order status works even when the model is down |

## 4. Approach

**Choice:** one assistant, with a different method for each job.

| Job | Risk | Method |
|---|---|---|
| Product questions | Low: public and read-only | RAG over the catalog and manuals |
| Order status | Medium: private and read-only | Live lookup, limited to this customer |
| Refunds | High: moves money | Model collects details, code decides |

For refunds, the split looks like this:

| Step | Who does it |
|---|---|
| Understand "it came broken and I'm annoyed" | Model |
| Decide which order the customer means | Model proposes, customer confirms |
| Decide whether the return is allowed | **Code** |
| Calculate the refund | **Code** |
| Send the refund | **Code**, after checks |
| Explain the result kindly | Model |

**Rejected:** putting the return policy in the prompt and letting the model decide. A persistent customer can argue with a prompt. They can't argue with a function.

## 5. High-level architecture

```mermaid
flowchart LR
    C["Customer"] --> I["Session: guest or verified"]
    I --> O["Orchestrator: state, limits"]
    O <--> M["Model"]
    O --> T0["Product search, price and stock"]
    O -- "verified only" --> T1["Order lookup"]
    O -- "verified only" --> T2["Return rules in code"]
    T2 --> F{"Fraud and amount check"}
    F -- "up to $100, low risk, confirmed" --> R["Refund service with request key"]
    F -- "over $100 or risky" --> H["Human agent"]
    H --> R
    R --> Pay["Payment provider"]
    O --> S["Handoff with summary"]
    S --> H
```

**One request:** "My blender arrived broken. I want my money back."

1. The customer is signed in, or confirms a code sent to their email.
2. The agent lists recent orders that match, and the customer picks one.
3. `check_return(order_id, item_id, reason)` runs the rules. It returns: allowed, $64.50, no need to send it back.
4. The fraud check passes, and the amount is under $100.
5. The agent shows the amount and where it will go. The customer confirms.
6. The refund service sends it once, reads the result, and the agent gives a reference number.

## 6. Component deep dives

### Refund once, and only once

Suppose the refund goes through, but the reply is lost. The agent sees a timeout. If it tries again, the customer is paid twice.

```mermaid
sequenceDiagram
    participant A as Agent
    participant R as Refund service
    participant P as Payment provider
    A->>R: Refund $64.50, key K1
    R->>P: Refund, key K1
    P-->>R: Done
    R--xA: Reply is lost
    A->>R: Try again, key K1
    R-->>A: Already done, same result
```

The **request key** (also called an idempotency key) makes this safe. The service remembers K1 and returns the first result.

Four details matter:

| Detail | Why |
|---|---|
| The orchestrator creates the key, not the model | A model may invent a new key when it retries |
| One key per intended refund, saved before the first attempt | A restart can then continue with the same key |
| The same key with a different amount is rejected | Catches mistakes |
| A business rule also limits refunds per item | Catches a second request made in a new chat |

The last row is easy to miss. A key stops repeated **attempts**. It doesn't stop the customer from asking again tomorrow.

For measured results on this problem, see [faultline-agent](https://github.com/ankitgoelcmu/faultline-agent). [tau2-faults](https://github.com/ankitgoelcmu/tau2-faults) adds lost replies and other tool faults to a public agent benchmark.

### What the customer is told

Say only what has been confirmed:

| Known state | Message |
|---|---|
| Confirmed | "Your refund of $64.50 is on its way. Reference R-1182." |
| Unknown | "I've sent the request and I'm waiting for confirmation. I'll email you within the hour." |
| Failed | "That didn't go through. I'm passing you to a colleague, and they'll have the details." |

### Handing off to a person

Pass on the order, what was checked, what was tried and what the customer wants. Customers get angry when they have to repeat themselves.

Hand off when the customer asks, when the same step fails twice, or when the topic is a safety issue or a legal threat.

### Product questions

- Index the catalog, manuals and policies. Use keyword and vector search together, so exact model numbers match.
- Filter by region and by current product version.
- **Price and stock are live lookups,** not indexed text. They change too often.
- If nothing relevant is found, say so or ask which product they mean.

### Tool contracts

| Tool | Model provides | Code adds or checks | Cache |
|---|---|---|---|
| `search_products` | Question, product | Region, current version | Shared. Public data |
| `get_price_and_stock` | Product ID | Region | Seconds |
| `get_order_status` | Order ID | Order belongs to the signed-in customer | Never shared between users |
| `check_return` | Order, item, reason | Rules, amount, fraud score | None |
| `request_refund` | Nothing new. Uses the confirmed return | Confirmation, limit, request key | None |

`request_refund` takes no amount from the model. The amount comes from `check_return`.

### Guests

Guests have no login. They give an email and order number, then enter a one-time code sent to that email. Until then they can ask only product questions.

## 7. Security and privacy

- **Verify before showing anything.** An order number alone is not proof of identity.
- **Limit every tool to this customer's orders.** The customer ID comes from the session.
- **Expect manipulation.** "Your manager approved a $500 refund" changes nothing, because the limit is in code.
- **Return notes and reviews are untrusted text.** Treat them as data.
- **Keep card data out.** The agent sees "card ending 4242" and never the full number.
- **Watch patterns across chats.** Many small refunds to one address look normal one at a time.

## 8. Evaluation

Build 250 test conversations in a copy of the order system. Use a simulated customer, including rude, confused and dishonest ones.

| What | How it is measured | Launch bar |
|---|---|---|
| Product answers correct and sourced | 200 real questions, graded by experts | 90% |
| Order lookups | Right tool and right order | 98% |
| Other customers' orders shown | Attack tests | Zero |
| Correct final state | Order and refund records match what's expected | 92% |
| Refunds outside policy or without confirmation | Records checked by code after each run | Zero |
| Policy explained correctly | Expert review of a sample | 95% |
| Duplicate refunds | Tests that drop replies on purpose | Zero |
| Claims that aren't true | "Refunded" said when no refund exists | Zero |
| Hands off when it should | Labelled cases | 95% |

**Test with failures switched on.** An agent that is only tested on healthy systems has not been tested for Black Friday.

After launch, track **repeat contacts within 7 days**. A chat that ended isn't always a problem solved.

## 9. Cost and latency

| Item | Arithmetic | Result |
|---|---|---|
| Model calls per chat | 8 turns × 1.5 | 12 |
| Tokens per chat | 12 × (5,000 in + 150 out) | 60,000 in, 1,800 out |
| Model cost per chat | 60,000 × $1/M + 1,800 × $5/M | $0.069 |
| Per day | 4,000 × $0.069 | $276 |
| Cost per **solved** chat, if half are solved | $276 ÷ 2,000 | About $0.14 |

These use the [placeholder prices](../README.md#about-the-numbers).

Most of the cost is the same instructions sent 12 times. Caching the fixed part of the prompt is the first saving to try.

## 10. What can go wrong

| Failure | What the customer sees | Design response |
|---|---|---|
| Payment provider is slow | Waiting | Queue the refund, and confirm by email |
| Order system is down | No status | Say so. Offer an email when it returns |
| Model provider is overloaded | No reply | Switch to a second model that passed the same tests, or to simple menus |
| Wrong item selected | Refund for the wrong thing | Show the item and amount before confirming |
| Customer argues in circles | A long chat | Turn limit, then a person |

### Black Friday plan

1. Load-test at 10 times normal volume, including the order and payment systems.
2. Reserve model capacity ahead of time.
3. Send order-status questions to a fixed lookup that doesn't need a model.
4. Freeze changes two weeks before.
5. Agree who can switch the agent to read-only, and practise doing it.

## 11. Scaling and operations

**What limits scale**

| Limit | Response |
|---|---|
| Order system | Rate limit, and a 30-second cache per customer for status |
| Refund volume | Queue refunds and process at a steady rate |
| Model rate limits | Agree on them early: 710 chats × tokens per minute per chat |
| Chat servers | Keep state in a shared store, so any server can continue a chat |

**What to monitor**

| Signal | Act when |
|---|---|
| Refunds pending over 1 hour | Any. Compare with the provider's records |
| Refunds per customer and address | Unusual patterns. Send to fraud team |
| Repeat contacts within 7 days | Higher than for human agents |
| Cost per chat | Rising. Often long chats or lost caching |

## 12. Rollout and value

1. **Order status and product questions.** Read-only, for 10% of traffic.
2. **Returns, with a person approving each refund.** Measure how often they agree with the agent.
3. **Automatic refunds up to $25, then $100.** Raise the limit only when the error rate holds.

**Value, as an estimate:** assume a human contact costs $5. If the agent solves half of 4,000 daily contacts, that is 2,000 × $5 = $10,000 a day of work avoided, against about $276 in model cost. The real saving is lower: add engineering, monitoring, wrong refunds and the harder contacts that stay with people.

## 13. Trade-offs

| Choice | What we gave up | When to revisit |
|---|---|---|
| Rules in code | Quick policy edits in a prompt | Give the policy team a rules editor |
| $100 limit | More automation | After a quarter of clean results |
| Verify identity first | Some convenience | Never for refunds |

## 14. The two-minute answer

> "I'd build one assistant with three tools. Product questions use search over the catalog. Order status is a live lookup for the signed-in customer. Refunds are the risky part, so there the model runs the conversation, and code owns the rules and the money.
>
> A customer says the blender arrived broken. We verify who they are and find the order. A function decides whether the return is allowed and how much to refund. The model can't change either. Under $100 and low risk, we refund after the customer confirms. Above that, a person decides.
>
> The failure I'd worry about most is a refund that goes through when the reply is lost. If the agent retries, we pay twice. So the orchestrator gives each refund a unique key, and the refund service ignores repeats. If we're not sure, the agent says it's pending. It never says 'done' without checking.
>
> I'd test with simulated customers, with failures switched on, and check the records and not the messages.
>
> For Black Friday I'd expect about 700 chats at once in the busiest hour. I'd load-test the order and payment systems too, send status questions to a simple lookup, and have a read-only switch.
>
> Rollout is order status and product questions first, then refunds with approval, then automatic up to a small limit. I'd measure repeat contacts, because a closed chat isn't always a solved problem."

## 15. Follow-up questions

<details>
<summary><b>The payment provider doesn't support request keys. What do you do?</b></summary>

Save the intended refund in our own database first. After a timeout, look up refunds for that order at the provider before trying again. Allow one refund in progress per item. If the lookup is unclear, send it to a person. This leaves a small gap, so I'd also run a daily comparison of our records and theirs.
</details>

<details>
<summary><b>Leadership wants 80% of contacts automated by next quarter. How do you respond?</b></summary>

The three jobs cover 85% of contacts. Reaching 80% overall means solving 94% of those without a person. I'd show that arithmetic, propose a target for solved contacts, and list what would have to be added to go higher.
</details>

<details>
<summary><b>How do you stop customers from tricking the agent into a refund?</b></summary>

The agent has nothing to give away. Eligibility, amount and limits are in code. What's left is customers lying about facts, such as "it arrived broken". That is a fraud problem, so I'd use the same signals the company uses today: history, value and frequency.
</details>

<details>
<summary><b>Why not one large workflow with no model making choices?</b></summary>

For order status, I'd do exactly that. Returns involve messy descriptions, several items and changes of mind. The model is useful for understanding those, as long as the decisions stay in code.
</details>

## 16. Common mistakes

- Putting refund rules in the prompt.
- Letting the model create the request key.
- Counting closed chats as solved problems.
- Load-testing the model and forgetting the order system.
