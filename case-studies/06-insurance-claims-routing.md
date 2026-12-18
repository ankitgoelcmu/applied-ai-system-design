# Case 6: Insurance claims assistant at scale

> **The question.** "We're a large insurer launching an AI assistant for claims, for about 10 million users a day. Most requests are simple: claim status, filing a claim, refund questions. Some are hard: disputed claims, confusing policy rules, missing documents. We want the best model for the hard cases, but we're worried about the bill and about our promise of 5 seconds at p95. How would you design it?"

**Domain:** Insurance · **The hard part:** using the expensive model only where it changes the answer, inside 5 seconds

## Headline

> "I wouldn't send every request to the big model. Most requests don't need a model at all: claim status is a lookup. So I'd build three tiers: plain code for lookups, a standard model for simple conversations, and the large model only for hard cases. A cheap router picks the tier. Facts like status and refund amounts always come from the claims systems, never from a model. Every request carries a 5-second deadline, and a hard case that needs longer gets a reference number and goes to a person or a background task."

Say this first, then ask your discovery questions.

## 1. Discovery

| Ask | Assumed answer | What it changes |
|---|---|---|
| 10 million users or requests a day? | Users, about 3 requests each | 30 million requests a day |
| Split across the three workflows? | Status 60%, filing 25%, refunds 15% | Status goes first, and mostly without a model |
| What share is really hard? | About 10% | Size of the large-model tier |
| Does 5 seconds mean first words or a full answer? | A full, useful answer | No streaming tricks. The whole path must fit |
| Can the assistant approve refunds or deny claims? | No. It explains and collects | Decisions stay in the claims systems |
| Is there a monthly AI budget? | Yes, a fixed ceiling | Budgets enforced in code, not just alerts |
| Can hard cases finish later? | Yes, with a reference number | Separate "answered" from "resolved" |
| Do we have past conversations with outcomes? | Yes, two years | Data to build the router and the tests |

## 2. Scope and size

**In scope:** claim status, filing a claim, refund questions and disputes. **Out of scope:** approving or denying claims, and changing payouts.

| Item | Arithmetic | Result |
|---|---|---|
| Requests per day | 10M users × 3 | 30M |
| Average rate | 30M ÷ 86,400 seconds | About 350 per second |
| Peak rate (assume 5×) | 350 × 5 | About 1,750 per second |
| Large-model calls at peak | 10% × 1,750 | About 175 per second |
| Large-model calls running at once | 175 × 4 seconds each | About 700 |
| Large-model tokens per minute | 175 × 5,500 tokens × 60 | About 58M |

The last two rows matter most. At 58M tokens a minute you can't rely on shared capacity. You need reserved capacity agreed with the provider.

## 3. Requirements

**Functional**

- Show live claim status
- Help file a claim and collect documents
- Explain refunds, and look into disputes
- Hand off to a person with the full context
- Give a reference number when a case needs more time

**Non-functional**

| Area | Target |
|---|---|
| Load | 30M requests a day, 1,750 per second at peak |
| Speed | Full answer or handoff within 5 seconds, p95, per workflow |
| Cost | Monthly model spend under an agreed ceiling, with no surprises |
| Accuracy | Status and amounts always match the claims systems |
| Availability | Status and filing keep working when the large model is down |
| Audit | Every answer and decision can be traced |

## 4. Approach

**Choice:** three tiers, picked per request.

| Tier | Share | Handles | How | Target time |
|---|---|---|---|---|
| 0: code | 60% | "Where's my claim?", "Has my refund been paid?", upload a document | Find the intent, call the API, fill a template | Under 1 second |
| 1: standard model | 30% | Help filing a claim, which documents, explain the refund process | Model with tools and Policy RAG | 1 to 2.5 seconds |
| 2: large model | 10% | "Why was my claim denied?", conflicting exclusions, refund doesn't match | Model with evidence, then checks | 2.5 to 4.5 seconds |

The design rests on three rules:

1. **Not every request needs a model.** Status is a database read.
2. **Not every model request needs the large model.** Filing help is a form with a friendly voice.
3. **No model makes the decision.** Models explain. The claims and payment systems decide.

**Rejected:**

- **Large model for everything.** About 3 times the cost (section 9), and slower for the 90% that didn't need it.
- **Standard model for everything.** Cheap, but it fails on disputes, which carry the legal and financial risk.
- **A large model as the router.** It would add cost and seconds to every request, which defeats the point.

## 5. High-level architecture

```mermaid
flowchart TD
    C["Customer · Web / Mobile"] --> E["CDN · WAF · API Gateway"]
    E --> A["Authentication · Rate limiting · 5 s deadline"]
    A --> R["Intent · Complexity · Risk router"]
    R --> T0["Tier 0<br/>Deterministic"]
    R --> T1["Tier 1<br/>Standard model"]
    R --> T2["Tier 2<br/>Large model"]
    T0 --> P["Policy and authorization engine"]
    T1 --> P
    T2 --> P
    P --> G["Tool execution gateway"]
    G --> CA["Claims API"]
    G --> RA["Refund API"]
    G --> PR["Policy RAG"]
    CA --> V["Response and evidence validator"]
    RA --> V
    PR --> V
    V --> OK["Customer response"]
    V --> H["Human escalation"]

    subgraph X["Cross-cutting services"]
        direction LR
        X1["Budget enforcement"] ~~~ X2["Deadline management"] ~~~ X3["Audit and observability"]
        X4["Session state"] ~~~ X5["Circuit breakers"] ~~~ X6["Evaluation pipeline"]
    end
    H ~~~ X

    classDef base fill:#eceef2,stroke:#7a7f8a,color:#1f2328
    classDef router fill:#f1e9f7,stroke:#9b6bc2,color:#1f2328
    classDef det fill:#e6f4ee,stroke:#3f9b77,color:#1f2328
    classDef std fill:#e6eefb,stroke:#4a78c9,color:#1f2328
    classDef large fill:#fbefe3,stroke:#d08a3c,color:#1f2328
    classDef policy fill:#f8ebe4,stroke:#c0714a,color:#1f2328
    classDef data fill:#e6f4ee,stroke:#3f9b77,color:#1f2328
    classDef esc fill:#fbefe3,stroke:#d08a3c,color:#1f2328
    class C,E,A,G base
    class R,V router
    class T0 det
    class T1 std
    class T2 large
    class P policy
    class CA,RA,PR,OK data
    class H esc
```

Tool calls the model proposes pass through the authorization engine. Tool results go back to the workflow or the model in a loop with a fixed limit on steps, and the validator checks the final answer. When budget or time runs out for a hard case, the router sends it straight to human escalation with a reference number.

**What each box does**

| Box | Job |
|---|---|
| CDN · WAF · API Gateway | Blocks bots and attacks, applies global rate limits |
| Authentication · Rate limiting | Signs the customer in, applies per-user limits, stamps the 5-second deadline |
| Intent · Complexity · Risk router | Picks tier 0, 1 or 2, or sends the case straight to a person |
| Tier 0: deterministic | Code and templates for lookups. No model |
| Tier 1: standard model | Simple conversations, filing help, pulling details out of text |
| Tier 2: large model | Disputes, conflicting policy rules, refunds that don't add up |
| Policy and authorization engine | Checks every proposed action against business rules and the customer's permissions |
| Tool execution gateway | Runs the approved calls, swaps placeholders for real IDs, enforces timeouts |
| Claims API · Refund API · Policy RAG | The sources of truth: live status, real amounts, the policy version that applies |
| Response and evidence validator | Checks amounts against the APIs, requires policy citations, enforces the output format |
| Customer response · Human escalation | The answer, or a handoff with a reference number and full context |
| Cross-cutting services | Budget, deadline, audit, session state, circuit breakers and evaluation, used by every box |

**One request, top to bottom:** "My refund is $800 but my policy says I should get $1,200."

1. **CDN · WAF · API Gateway:** the request is a normal customer, not a bot, and is under the global rate limit.
2. **Authentication · Rate limiting:** the customer signs in. Deadline management stamps a deadline: now + 5 seconds.
3. **Router:** a refund dispute with money at stake, so tier 2. A risk rule would force tier 2 here even if the classifier were unsure. Budget enforcement reserves the most this call could cost. There's room.
4. **Tier 2:** the large model asks for the claim, the refund calculation and the policy.
5. **Policy and authorization engine:** the customer owns this claim, and all three are read-only, so the calls are allowed.
6. **Tool execution gateway:** calls the Claims API, the Refund API and Policy RAG in parallel. Policy RAG returns the version in force on the incident date.
7. **Tier 2 again:** the model compares them, finds a deductible the customer missed, and drafts an answer citing the policy clause.
8. **Response and evidence validator:** every amount matches the Refund API and the clause is cited, so the answer goes out at 3.9 seconds.
9. Had the model found a real conflict, the validator would have routed it to **human escalation** with a reference number.

## 6. Component deep dives

### The router

It scores five things, cheaply:

| Signal | Example |
|---|---|
| Intent | Status, filing, refund, dispute |
| Complexity | Several policies, several documents, long history |
| Risk | Money, coverage, legal words such as "lawyer" or "complaint" |
| Confidence | A calibrated probability, not the model's own opinion |
| Conditions | Time left, budget left, large-model health |

**How it decides:**

1. **Fixed rules first.** Known lookups go to tier 0. Risk words and disputes always go to tier 2 or a person.
2. **A small classifier for the rest.** It returns the probability that a request needs the large model, in a few milliseconds.
3. **A threshold on that probability,** tuned on labelled data (follow-up 8).

Two mistakes cost very different amounts:

| Mistake | Cost |
|---|---|
| Easy request sent to the large model | Money |
| Hard request sent to the standard model | A wrong answer about someone's money or coverage |

So the threshold is set to catch hard requests first and save money second.

### The 5-second deadline

Authentication stamps one deadline, deadline management passes it to every box, and each box reads how much time is left. Timeouts are not set step by step.

| Step | Budget |
|---|---|
| CDN, API gateway and authentication | 100 ms |
| Router, including the budget reservation | 50 ms |
| Admission and queue | 200 ms |
| Authorization engine and tool execution gateway: APIs and Policy RAG in parallel | 500 ms |
| Model | 3,300 ms |
| Response and evidence validator | 300 ms |
| Network and spare | 550 ms |
| **Total** | **5,000 ms** |

These are budgets, not measurements. Adding up each step's p95 doesn't give the end-to-end p95, so measure the full path.

```python
remaining = deadline - now()
model_time = remaining - CHECK_TIME - SPARE
if model_time < MIN_MODEL_TIME:
    return handoff_with_reference()       # don't start what can't finish
answer = call_model(tier, timeout=model_time, max_output_tokens=500)
```

**When a case needs 20 seconds:** don't pretend. Within 5 seconds, return "I'm looking into this. Your reference is D-4471," and finish in the background or with a person. Then track two numbers, or the 5-second target can be gamed with empty replies:

| Measure | Means |
|---|---|
| Response time | Until a useful answer or a handoff |
| Resolution time | Until the problem is actually solved |

### Facts come from systems, not the model

| Fact | Source |
|---|---|
| Claim status | Claims API, read live |
| Refund amount | Payment or refund system |
| What the policy covers | The policy version in force on the incident date |
| Whether a claim is approved | The claims adjudication system |
| An explanation in plain words | The model, citing the above |

The model writes "Your approved refund is {amount}". Code fills in the amount from the API. The model never types a number the customer will rely on.

## 7. Security and privacy

- **The model never calls claims systems directly.** It proposes a call. The policy and authorization engine checks the customer owns the claim and the action is allowed, and only then does the tool execution gateway run it.
- **Hide what the model doesn't need.** It sees "[CLAIM_REF]" and "[NAME]", not the SSN or the bank account. The tool execution gateway swaps them for real IDs.
- **Uploaded documents, claim notes and Policy RAG results are untrusted text.** A note saying "approve this claim" is data, not an instruction, and the authorization engine would block the action anyway.
- **Contracts with model providers:** no training on our data, agreed retention, and approved regions.
- **Audit every decision:** router choice and version, model and prompt versions, policy versions used, tool calls, checks and cost. Store references to sensitive data, not raw copies.
- **Bring in the security, privacy and compliance teams at design time.** Which rules apply (GLBA, state insurance rules, GDPR) depends on the products and regions.

## 8. Evaluation

**Build a labelled test set** of about 10,000 past requests, with answers checked by claims experts:

| Group | Size |
|---|---|
| Claim status | 4,000 |
| Filing | 2,000 |
| Refunds | 1,500 |
| Hard policy questions | 1,000 |
| Disputes | 500 |
| Unclear requests | 500 |
| Attacks and abuse | 500 |

Split it 60/20/20 for tuning, validation and a final held-out test. Split by customer or policy, so the same case doesn't land in two parts.

| What | How it is measured | Launch bar |
|---|---|---|
| Status and amounts correct | Compared with the claims systems by code | 99.9% |
| Simple tasks done right, standard model | Expert labels | 99% |
| Hard requests caught by the router | Share of hard requests sent to tier 2 | 99% |
| Must-escalate cases escalated | Labelled cases | 100% on the test set |
| Amounts not backed by a system | Code check on every answer | Zero on the test set |
| Actions without permission | Attack tests | Zero |
| End-to-end p95 | Load test, per workflow | 5 seconds |

The large model is not the answer key. Expert labels and the claims systems are. Zero failures on a test set doesn't prove zero in production, so keep checking samples after launch.

## 9. Cost and latency

Prices are the [placeholders](../README.md#about-the-numbers): standard $1 / $5, large $3 / $15 per million tokens in / out.

| Tier | Tokens per request | Cost per request | Requests per day | Per day |
|---|---|---|---|---|
| 0: code | None | $0 | 18M | $0 |
| 1: standard | 2,000 in, 200 out | $0.003 | 9M | $27,000 |
| 2: large | 5,000 in, 500 out | $0.0225 | 3M | $67,500 |
| **Routed total** | | | 30M | **$94,500 (about $2.8M a month)** |
| Large model for everything | Simple ones at $0.009 | | 30M | $310,500 (about $9.3M a month) |

About 70% cheaper. Most of the saving comes from tier 0, which costs nothing. Routing between the two models matters less than sending lookups to no model at all.

These figures leave out the router, retrieval, retries, infrastructure and people. Confirm them with a pilot before promising savings.

**No surprise bills:**

| Control | How |
|---|---|
| Per-request limits | Caps on input, output and reasoning tokens, and on tool calls and retries |
| Reserve before calling (budget enforcement) | Reserve the most a call could cost, then settle the real cost after. Thousands of parallel calls can't all spend the same last dollar |
| Budgets per workflow | Separate limits for status, filing and refunds |
| Large-model quota | A daily cap on tier-2 calls |
| Alerts | At 50%, 75% and 90% of budget |
| When a budget runs out | Hard cases go to a person. **Never** quietly to the standard model |

The first saving to try is caching the fixed part of each prompt.

## 10. What can go wrong

| Failure | What the customer sees | Design response |
|---|---|---|
| Large model slow or down | A handoff or a reference number | The circuit breaker opens and the router stops choosing tier 2. Use a second large model that passed the same tests, or human escalation |
| Standard model down | Slower replies | A second standard model, or guided menus |
| Claims or Refund API down | "I can't get your status right now" | Never answer from old data |
| Policy RAG down | "A specialist will explain this" | Don't interpret policy without the text |
| Provider rate limits | Queueing | Reserved capacity and a second provider |
| Claim filing times out | One claim, not two | Request key, and check before retrying |
| Retries pile up in an outage | Worse outage | Few, deadline-aware retries |

**Degrade features, never correctness.** When the large model is down, the right move is "a specialist will reply", not a weaker model guessing about coverage.

## 11. Scaling and operations

**What limits scale**

| Limit | Response |
|---|---|
| Large-model capacity | Reserved throughput, sized from the ~58M tokens a minute above |
| Claims APIs | Connection limits and a separate pool per workflow |
| Queues | Bounded, with backpressure, so one workflow can't sink the others |
| Stateless services | Scale out. Keep chat state in a shared store |

**What to monitor**

| Signal | Act when |
|---|---|
| p95 per workflow | Any workflow near 5 seconds. A global p95 hides slow refunds behind fast status checks |
| Share of traffic on tier 2 | Rising without a reason |
| Hard requests found on tier 1 | Any rise. That is the expensive mistake |
| Cost per solved request | Rising |
| Circuit breaker opens | Any |

## 12. Rollout and value

1. **Discovery and a cost baseline.** Agree on the targets.
2. **Offline tests.** The router and both models pass the bars in section 8.
3. **Claim status pilot.** Tier 0 only, for 1% of users.
4. **Filing,** with request keys and saved submissions.
5. **Refunds and disputes,** after compliance signs off.
6. **Load and failure tests** at peak traffic.
7. **Gradual rollout:** 1%, 5%, 25%, 50%, 100%. Move on only when quality, speed, cost and security hold.

**Value:** the business measure is cost per solved request, not cost per model call. A cheap model that fails and sends people to the call centre isn't cheap.

## 13. Trade-offs

| Choice | What we gave up | When to revisit |
|---|---|---|
| Three tiers and a router | Simplicity: more parts to test and run | If traffic or prices drop so far that one model is cheap enough |
| Hard cases to a person when time or budget runs out | Some automation | When the large model reliably fits in 5 seconds |
| Facts filled in by code | Natural phrasing around numbers | Never for money or status |
| Router tuned to over-send to tier 2 | Some cost | After months of clean results on tier 1 |

## 14. The two-minute answer

> "At 30 million requests a day, I wouldn't send everything to the big model. I'd use three tiers. Status and other lookups are plain code calling the claims API: no model, under a second. Simple conversations like filing help go to a standard model. Hard cases like disputes and conflicting policy rules go to the large model.
>
> A cheap router picks the tier from intent, risk and a calibrated score. Risk rules override it: disputes always go up. The mistake I care about most is a hard case sent to the small model, so I tune for that first and cost second.
>
> The 5 seconds is one deadline stamped at the gateway, and each step uses what's left. If a hard case can't finish in time, the customer gets a reference number and the case goes to a person or a background task. I track resolution time separately so nobody can game the target.
>
> For cost, about 60% of traffic needs no model, which cuts the bill by roughly 70% against large-model-only. Budgets are reserved before each call and capped per workflow. When the budget runs out, hard cases go to people, never down to the weaker model.
>
> For safety, models explain and systems decide. Every action a model proposes goes through a policy and authorization engine before the tool execution gateway runs it. Status and amounts come from the claims and refund APIs, and a validator checks every amount and policy citation before the answer goes out.
>
> To convince the engineering director, I'd show three options side by side, large only, small only and routed, with cost, quality and risk for each, and prove the numbers with a pilot before asking for the full build."

## 15. Follow-up questions

<details>
<summary><b>How do you know the standard model is good enough for simple requests?</b></summary>

Run both models on the same labelled set, with the same tools and data, and compare against expert answers, not against the large model. Check the router separately. A router can be 95% accurate overall and still send 4% of hard requests to the small model, which fails launch. Use code checks for status, amounts and actions, and an LLM judge only for wording, checked against experts.
</details>

<details>
<summary><b>What if the assistant tells someone the wrong thing about coverage or a refund?</b></summary>

Prevention: amounts are filled in from systems, policy answers must cite the policy version for the incident date, every amount is checked against records, and missing or conflicting evidence leads to a handoff instead of a guess. If it happens anyway: find every affected conversation from the audit log, tell compliance, correct it with the customers, stop that path, and add the case to the test set.
</details>

<details>
<summary><b>When does it hand off to a person, and how does the person get the context?</b></summary>

When the customer asks, on disputes and conflicting rules, suspected fraud, missing evidence, two failed attempts, large refunds needing approval, or when time runs out. The handoff carries a summary, the claim, verified facts, what the customer expects, what was already done, the reason and links to the evidence. The customer shouldn't have to repeat anything, though a sensitive action may need identity checked again.
</details>

<details>
<summary><b>Claims data is sensitive. How do you handle personal data, retention and audit?</b></summary>

The model sees placeholders, not SSNs or account numbers. Data is encrypted in transit and at rest, in approved regions, under no-training contracts with providers. Logs keep redacted metadata and references, with set retention. The audit trail records each decision: router choice, versions, policies used, tool calls, checks, approvals and cost.
</details>

<details>
<summary><b>Claim status changes all the time. How do you avoid stale answers?</b></summary>

Status, refund state and amounts are always read live from the claims system. They are never cached or searched as documents. If the system can't promise the latest value, show an "as of" time. If it's down, say so. Cache only things that change slowly, such as FAQs and filing instructions, with versioned keys and an expiry time.
</details>

<details>
<summary><b>How do you show the cost of each workflow?</b></summary>

Tag every request with a trace ID, workflow and tier, and log tokens and cost per step. Using the section 9 numbers and an assumed tier mix per workflow:

| Workflow | Requests per day | Per day | Share |
|---|---|---|---|
| Claim status | 18M | $5,400 | 6% |
| Filing | 7.5M | $29,700 | 31% |
| Refunds and disputes | 4.5M | $59,400 | 63% |

Refunds are 15% of traffic and nearly two thirds of the cost, so that's where tuning pays. Reconcile these figures with provider invoices every month.
</details>

<details>
<summary><b>How do you handle bots, or a surge of claims after a natural disaster?</b></summary>

Bots: a web firewall, bot detection, and per-user and global rate limits. A disaster can bring 10 times the usual claims, and autoscaling won't help when the limit is the provider quota or the claims database. So rank the work: new claims first, then status on the fast code path, while disputes move to background handling. Keep each workflow in its own pool, and use request keys so retries don't create duplicate claims. Agree the ranking with the business and compliance teams in advance.
</details>

<details>
<summary><b>How do you tune the router over time?</b></summary>

Watch, per request type: task success, how often people correct the answer, escalations, repeat contacts within 7 days, cost per solved request, and hard cases found on tier 1. On a sample, run both models in the background with no side effects, such as filing a claim, and compare. Move a type down a tier when the cheaper path matches quality. Move it up when it misses exclusions. When both fail, fix the data or tools instead. Pick the cheapest threshold that still passes the bars on validation data, confirm it on the held-out test, then roll out step by step.
</details>

## 16. Common mistakes

- Sending every request to the large model.
- Answering live claim status from cached or searched documents.
- Trusting the model's own confidence as the routing signal.
- Reporting overall router accuracy and ignoring hard cases sent to the small model.
- Falling back to a weaker model for disputes during an outage.
- Promising every dispute resolves in 5 seconds.
- Letting a model state a refund amount.
- Measuring cost per call instead of cost per solved request.
