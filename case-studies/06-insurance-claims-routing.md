# Case 6: Insurance claims assistant at scale

> **The question.** "We're a large insurer launching an AI assistant for claims, for about 10 million users a day. Most requests are simple: claim status, filing a claim, refund questions. Some are hard: disputed claims, confusing policy rules, missing documents. We want the best model for the hard cases, but we're worried about the bill and about our promise of 5 seconds at p95. Our CISO is also skeptical: where the data is stored, whether providers train on it, how long it's kept and how personal data is protected. How would you design it, and how would you win the CISO over?"

**Domain:** Insurance · **The hard part:** using the expensive model only where it changes the answer, inside 5 seconds, with a CISO who has to say yes

## Headline

> "Three tiers: plain code for lookups like claim status, a standard model for simple conversations, and the large model only for hard cases. A cheap router picks the tier. Facts come from the claims systems, never the model. One 5-second deadline covers every step, and a hard case that needs longer gets a reference number. For the CISO: approved regions only, no training on our data, short retention, and personal data masked before any model."

Say this first, then ask discovery questions.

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
| Where must data be stored and processed? | US only. EU customers in the EU | Providers and regions per customer group |
| Can claims data go to an outside model provider? | Yes, under contract, with no training | API for the large tier. Open-weight option for the standard tier |
| How long can chats and logs be kept? | 90 days for chats, 7 years for decision records | Separate stores and retention for each |
| Which fields are most sensitive? | SSN, bank details, medical notes | Masked before the model, never logged |
| Which rules apply? | GLBA, state insurance rules, GDPR for EU customers | Compliance team in from day one |
| What does the CISO need to sign off? | A security review and evidence from tests | Plan the review and the evidence early |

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

- At ~58M tokens a minute, reserve large-model capacity with the provider.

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
| Writes | Each claim, refund request and dispute is created once, even after retries |
| Availability | 99.95% for the assistant. Status and filing keep working when the large model is down |
| Audit | Every answer and decision can be traced |

## 4. Approach

**Choice:** three tiers, picked per request.

| Tier | Share | Handles | How | Target time |
|---|---|---|---|---|
| 0: code | 60% | "Where's my claim?", "Has my refund been paid?", upload a document | Find the intent, call the API, fill a template | Under 1 second |
| 1: standard model | 30% | Help filing a claim, which documents, explain the refund process | Model with tools and Policy RAG | 1 to 2.5 seconds |
| 2: large model | 10% | "Why was my claim denied?", conflicting exclusions, refund doesn't match | Model with evidence, then checks | 2.5 to 4.5 seconds |

- **Not every request needs a model.** Status is a database read.
- **Not every model request needs the large model.** Filing help is a form with a friendly voice.
- **No model makes the decision.** Models explain. Claims and payment systems decide.

**Rejected:**

- **Large model for everything:** ~3× the cost, and slower for the 90% that don't need it.
- **Standard model for everything:** fails on disputes, where the legal and financial risk is.
- **A large model as the router:** adds cost and seconds to every request.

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

- Model-proposed tool calls go through the authorization engine before the gateway runs them.
- Tool loops have a step limit. The validator checks every answer before it goes out.

**One request:** "My refund is $800 but my policy says $1,200."

1. **Gateway and sign-in:** not a bot, under rate limits. Deadline set: now + 5 s.
2. **Router:** refund dispute, money at stake → tier 2. Budget reserved.
3. **Authorization + tool gateway:** fetch claim, refund calculation and policy (version on the incident date) in parallel.
4. **Large model, called once:** finds a missed deductible, cites the clause.
5. **Validator:** amounts match the Refund API, clause cited → answer at 3.9 s.
6. A real conflict instead → human escalation with a reference number.

## 6. Component deep dives

### The router

- **Signals:** intent, complexity, risk (money, coverage, "lawyer"), calibrated confidence, and time, budget and model health.
- **Rules first:** lookups → tier 0. Disputes and risk words → tier 2 or a person, always.
- **Small classifier for the rest:** probability the request needs the large model, in milliseconds.
- **Threshold tuned on labelled data** (follow-up 8).
- **Mistakes aren't equal:** easy → large costs money. Hard → standard risks a wrong answer about money or coverage. Tune to catch hard requests first.

### Model strategy

- **Large tier: a closed model through an API.** Hardest reasoning, low and uneven volume (10%). Pay per token.
- **Standard tier: test an open-weight model.** High, steady volume (9M a day) is where self-hosting can pay, and data stays inside. Start on an API and move only if it passes the same tests and the cost math holds.
- **A tested backup for each tier,** from a second provider, so an outage doesn't stop the service.
- **A model gateway** in front of all models: keys, quotas, fallback, version pinning and cost per call in one place.
- **Pin versions.** A provider update is a release: rerun the test set before switching.
- More detail: [open or closed model](../framework/08-follow-up-questions.md#12-open-or-closed-model-how-do-you-choose).

### The 5-second deadline

| Step | Budget |
|---|---|
| Gateway and sign-in | 100 ms |
| Router and budget reservation | 50 ms |
| Queue | 200 ms |
| Authorization, APIs and Policy RAG in parallel | 500 ms |
| Model | 3,300 ms |
| Validator | 300 ms |
| Network and spare | 550 ms |
| **Total** | **5,000 ms** |

- **One deadline,** set at sign-in and passed to every step. Each step uses what's left.
- **One large-model call:** fetch the evidence first. 3.3 s doesn't fit a loop.
- **Not enough time left?** Don't start the call. Hand off with a reference number.
- **Case needs 20 s?** Reply within 5 s with a reference number and finish in the background.
- **Track two numbers:** response time and resolution time, so the target can't be gamed with empty replies.

### Facts come from systems, not the model

| Fact | Source |
|---|---|
| Claim status | Claims API, read live |
| Refund amount | Refund system |
| What the policy covers | Policy version on the incident date |
| Claim approved or denied | Claims adjudication system |
| Plain-language explanation | The model, citing the above |

- The model writes "Your refund is {amount}". Code fills in the number.

### Writes happen once: request keys

- The assistant files claims and submits refund requests and disputes. A write can time out after it already went through, and a retry creates a duplicate.
- **Fix: a request key** (idempotency key). Same key on every retry, so the API returns the first result instead of creating a second.
- **The workflow creates the key,** not the model, and saves it before the first attempt.
- **Timeout = unknown,** not failed. Check the API before telling the customer anything.
- **One open refund request per claim,** as a business rule. A key doesn't stop a second request in a new chat.
- More detail: [Case 4](04-retail-service-agent.md#refund-once-and-only-once).

## 7. Security, privacy and the CISO

Answer the [five security questions](../framework/04-security-and-privacy.md#five-questions-to-answer-in-every-design):

| Question | Answer |
|---|---|
| Who is asking? | Customer sign-in. Identity comes from the session, never from chat text |
| What can they see? | Only their own claims. Checked before data reaches the model |
| What can they do? | Only what the authorization engine allows. The model proposes, code decides |
| Where does the data go? | Approved regions, no-training contracts, agreed retention. The model sees placeholders, not SSNs or bank details |
| Can we show what happened? | Audit of route, versions, policies used, tool calls, checks and cost. References, not raw data |

- **Untrusted text:** uploaded documents, claim notes and RAG results are data, not instructions.

### Winning over a skeptical CISO

Don't argue. Take each worry, show the control, and offer proof.

| Worry | Control | Proof to offer |
|---|---|---|
| **Data residency** | Models and storage run only in approved regions. EU customers' data stays in the EU. The model gateway blocks calls to other regions | Provider region terms, and gateway logs showing every call's region |
| **Training on our data** | Enterprise contract: no training on inputs or outputs | The signed terms, reviewed by legal |
| **Retention** | Zero or minimal retention at the provider. Our side: 90 days for chats, 7 years for decision records, then automatic deletion | Provider terms, and deletion job reports |
| **Privacy** | SSNs, bank details and medical notes are masked before the model and never logged. Only what each task needs is sent | Test results showing no sensitive fields in prompts or logs |
| **Leaks between customers** | Customer ID from the session. Every tool checks ownership | Attack test results: zero cross-customer reads |
| **"Still too risky"** | Offer an open-weight model in our own cloud for the most sensitive work. Nothing leaves our environment | A pilot on that setup with the same tests |

- **Bring the CISO in early.** Ask which data worries them most, and start without it if needed.
- **Start low-risk:** claim status first, which sends no personal data to any model.
- **Give them an off switch:** they can turn off any tier or provider at the model gateway.

## 8. Evaluation

- **Test set:** about 10,000 past requests labelled by claims experts, weighted toward refunds, disputes and attacks.
- **Split 60/20/20** by customer, so the same case isn't in two parts.
- **The answer key is experts and the claims systems,** not the large model.

| What | Launch bar |
|---|---|
| Status and amounts match the systems | 99.9% |
| Simple tasks right on the standard model | 99% |
| Hard requests sent to tier 2 | 99% |
| Must-escalate cases escalated | 100% |
| Amounts not backed by a system | Zero |
| Actions without permission | Zero |
| Duplicate claims or refund requests | Zero |
| p95 per workflow | 5 s |

## 9. Cost and latency

[Placeholder prices](../README.md#about-the-numbers): standard $1 / $5, large $3 / $15 per million tokens in / out.

| Tier | Tokens per request | Cost | Requests per day | Per day |
|---|---|---|---|---|
| 0: code | None | $0 | 18M | $0 |
| 1: standard | 2,000 in, 200 out | $0.003 | 9M | $27,000 |
| 2: large | 5,000 in, 500 out | $0.0225 | 3M | $67,500 |
| **Routed** | | | 30M | **$94,500 (~$2.8M a month)** |
| Large for everything | | | 30M | $310,500 (~$9.3M a month) |

- **About 70% cheaper.** Most of it from sending simple requests to the standard model. Tier 0 adds the rest.
- Excludes router, retrieval, retries, infrastructure and people. Confirm with a pilot.

**No surprise bills:**

- Caps per request: tokens, tool calls, retries.
- Reserve the maximum cost before each call, settle after.
- Separate budgets per workflow, and a daily cap on tier-2 calls.
- Alerts at 50%, 75% and 90%.
- Budget gone → hard cases get a reference number and wait. **Never** sent to the weaker model.
- First saving to try: cache the fixed part of each prompt.

## 10. What can go wrong

| Failure | Response |
|---|---|
| Large model slow or down | Circuit breaker. Tested backup model, or queue with a reference number |
| Standard model down | Backup model, or guided menus |
| Claims or Refund API down | Say so. Never answer from old data |
| Policy RAG down | Don't interpret policy. Offer a specialist |
| Write times out | Same request key, check before retrying |
| Retries pile up | Few, deadline-aware retries |

- **Degrade features, never correctness.**
- **People can't take 175 hard cases a second.** In an outage, queue them. Only urgent ones go to a person right away.

## 11. Scaling and operations

- **Large-model capacity:** reserve it (~58M tokens a minute at peak).
- **Claims API:** ~1,000 status reads a second at peak. Check capacity early.
- **Isolation:** separate pools and bounded queues per workflow.
- **Stateless services:** scale out, chat state in a shared store.
- **Monitor:** p95 per workflow (a global p95 hides slow refunds), tier-2 share, hard requests found on tier 1, cost per solved request, circuit breaker opens.

## 12. Rollout and value

1. Offline tests pass the section 8 bars.
2. Claim status pilot: tier 0 only, 1% of users.
3. Filing, with request keys.
4. Refunds and disputes, after compliance signs off.
5. Load and failure tests at peak.
6. Ramp 1% → 5% → 25% → 100% while quality, speed and cost hold.

- **Value:** measure cost per solved request, not per model call.

## 13. Trade-offs

| Choice | Gave up | Revisit when |
|---|---|---|
| Three tiers and a router | Simplicity | One model becomes cheap enough |
| Queue hard cases when out of time or budget | Some automation | The large model fits in 5 s reliably |
| Code fills in facts | Natural phrasing | Never, for money or status |
| Router errs toward tier 2 | Some cost | Months of clean tier-1 results |

## 14. The two-minute answer

> "At 30 million requests a day, I wouldn't send everything to the big model. Three tiers: lookups like claim status are plain code calling the API, simple conversations go to a standard model, and disputes go to the large model.
>
> A cheap router picks the tier. Risk rules override it, and I tune it to catch hard cases first, because a hard case on the small model is the costly mistake.
>
> One 5-second deadline is set at sign-in and every step uses what's left. For hard cases I fetch the evidence first and call the large model once. If it can't finish in time, the customer gets a reference number.
>
> Routing cuts cost by about 70%. Budgets are reserved per call and capped per workflow. If the budget or the large model runs out, hard cases wait in a queue, never on the weaker model.
>
> For models, the large tier is a closed model on an API, and I'd test an open-weight model for the standard tier, because that volume is high and steady. Each tier has a tested backup behind one model gateway.
>
> For the CISO, I'd take each worry with a control and proof: approved regions only, no-training contracts, short retention with automatic deletion, and sensitive fields masked before any model. If that's still too much, the most sensitive work can run on an open-weight model in our own cloud. And I'd start with claim status, which sends no personal data to a model.
>
> Models explain, systems decide: actions go through an authorization engine, writes carry request keys, and a validator checks every amount and citation against the APIs."

## 15. Follow-up questions

<details>
<summary><b>How do you know the standard model is good enough?</b></summary>

- Run both models on the same labelled set, scored against experts, not the large model.
- Check the router separately. 95% overall accuracy can still hide 4% of hard cases on the small model.
- Code checks for status, amounts and actions. LLM judge only for wording, checked against experts.
</details>

<details>
<summary><b>What if it gives wrong coverage or refund information?</b></summary>

- **Prevent:** amounts from systems, policy citations required, conflicts → handoff, not a guess.
- **If it happens:** find affected chats in the audit log, tell compliance, correct with customers, stop that path, add the case to the tests.
</details>

<details>
<summary><b>When does it hand off to a person?</b></summary>

- Customer asks, disputes, conflicting rules, suspected fraud, missing evidence, two failed attempts, large refunds.
- Pass a summary, verified facts, what was done, the reason and evidence links, so the customer never repeats themselves.
</details>

<details>
<summary><b>How do you handle personal data and audit?</b></summary>

- Placeholders for the model. Encryption in transit and at rest. Approved regions. No-training contracts.
- Logs keep redacted metadata with set retention. Audit records every decision and its versions.
</details>

<details>
<summary><b>How do you avoid stale claim status?</b></summary>

- Status and amounts are always read live. Never cached, never from RAG.
- Show an "as of" time if freshness isn't guaranteed. If the API is down, say so.
- Cache only slow-changing content, such as FAQs, with an expiry time.
</details>

<details>
<summary><b>How do you show cost per workflow?</b></summary>

- Tag every request with workflow and tier, and log tokens and cost per step.

| Workflow | Per day | Share |
|---|---|---|
| Claim status | $5,400 | 6% |
| Filing | $29,700 | 31% |
| Refunds and disputes | $59,400 | 63% |

- Refunds are 15% of traffic and nearly two thirds of the cost, so tune there first.
</details>

<details>
<summary><b>Bots, or a surge after a natural disaster?</b></summary>

- Bots: firewall, bot detection, rate limits.
- Surge: autoscaling won't fix provider quotas or the claims database. Rank the work: new claims first, status on the code path, disputes to background.
- Separate pools per workflow, and request keys so retries don't duplicate claims.
</details>

<details>
<summary><b>How would you convince the engineering director?</b></summary>

| | Large only | Standard only | Routed |
|---|---|---|---|
| Cost per month | $9.3M | $3.1M | $2.8M |
| Disputes | Good | Fails | Good, or a person |
| Model outage | All stops | All stops | Status still works |
| Build effort | Lowest | Low | Highest |

- Admit the extra effort. Start with tier 0 and one model, and prove the numbers with a 1% pilot.
</details>

<details>
<summary><b>How do you tune the router over time?</b></summary>

- Watch per request type: success, corrections, escalations, repeat contacts, cost per solved request.
- Shadow-run both models on a sample, with no side effects.
- Move a type down when the cheaper tier matches quality, up when it misses exclusions.
- Pick the cheapest threshold that passes the bars on validation data, confirm on the held-out test, then ramp.
</details>

## 16. Common mistakes

- Sending every request to the large model.
- Answering claim status from a cache or RAG.
- Routing on the model's own confidence.
- Ignoring hard cases sent to the small model.
- Falling back to a weaker model for disputes.
- Letting a model state a refund amount.
- Retrying a write without a request key.
- Measuring cost per call instead of per solved request.
