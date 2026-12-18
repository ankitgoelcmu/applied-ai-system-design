# AI system design framework

An AI design interview is usually 30 to 60 minutes on a prompt like "Design a support assistant for our customers." It tests whether you can turn a vague request into a system that is useful, safe, measurable and affordable. Candidates fail more often on missing evaluation and cost math than on missing boxes in the diagram.

**Contents:** [How AI design differs](#how-ai-design-differs) · [The 9-step answer](#the-9-step-answer) · [How to talk through it](#how-to-talk-through-it) · [Choosing an approach](#choosing-an-approach) · [Security](#security-five-questions) · [Evaluation](#evaluation) · [Building blocks](#building-blocks) · [Talking to executives](#talking-to-executives) · [What interviewers grade](#what-interviewers-grade) · [Red flags](#red-flags) · [Practice](#practice)

## How AI design differs

Classic system design still applies: load balancing, queues, caching, sharding. Five things change:

| | Classic system | AI system |
|---|---|---|
| Core part | Code you wrote and control | A model you don't control, treated as a fallible, versioned dependency |
| Correctness | Proven with tests | Measured: evaluation sets replace proofs |
| Cost | Each request costs almost nothing | Each request costs real money. Token math is capacity planning |
| Speed | One latency number | First token, tokens per second, and agent loops that take seconds to minutes |
| Failures | Crashes and timeouts | Also wrong answers, prompt injection, and drift after a model update |

If your design would be the same with ordinary code where the model sits, you haven't answered an AI design question.

## The 9-step answer

| Step | Question you're answering | 60 min | 45 min | 30 min |
|---|---|---|---|---|
| 1. Discovery | What problem is worth solving, and for whom? | 7 | 6 | 5 |
| 2. Requirements and size | What must it do, and how big is it? | 5 | 4 | 3 |
| 3. Approach | What's the simplest thing that could work? | 5 | 4 | 3 |
| 4. Architecture | What are the parts, and how does one request flow? | 10 | 8 | 6 |
| 5. Deep dive | How does the hardest part work? | 10 | 8 | 4 |
| 6. Security and privacy | Who can see and do what? | 6 | 4 | 3 |
| 7. Evaluation | How will we know it's good enough? | 7 | 5 | 3 |
| 8. Cost, latency, reliability | Can we afford it, and what happens when it breaks? | 5 | 3 | 1 |
| 9. Rollout and trade-offs | How do we launch safely, and what did we give up? | 5 | 3 | 2 |

Running behind? Shorten the architecture. Keep time for evaluation and failures: most candidates never reach them.

### 1. Discovery

Customers ask for a solution ("we want a chatbot"). Find the problem behind it. Ask four or five of these, the ones whose answers would change your design:

| Ask | Why it matters |
|---|---|
| Who does this today, and what are the steps? | Where AI helps and where it doesn't |
| How often, and how long does it take? | Baseline for value and size |
| What happens when it's wrong? | How much checking you need |
| Which systems hold the data, and who can see what? | Usually the hardest part of the build |
| Does it only answer, or also act? | Actions need approval, undo and audit |
| Where must data stay, and can it go to a model provider? | Regions, providers, retention |
| What would success look like in 90 days? | Turns "better" into a number |

End by saying back the scope, including what's **out**: "So the goal is to cut handling time for returns in one region. It can propose refunds; refunds over a limit go to a person. Success is 30% faster with no rise in refund errors. Right?"

### 2. Requirements and size

- **Functional:** what it must do, in five or six bullets.
- **Numbers:** users, requests a day, peak per second, documents, tokens per request.
- **Targets:** p95 latency (first words or full answer?), accuracy on what, availability, cost ceiling.
- Translate vague words: "accurate" → which errors, how often, who checks. "Secure" → who sees what, where it's processed, how long it's kept.

### 3. Approach

Start with the simplest thing that could work, and say what would make you add more. Default order: **plain code → prompt → RAG → tools → workflow → agent**. Fine-tuning is for style, format or a narrow skill, never for facts that change. See [Choosing an approach](#choosing-an-approach).

### 4. Architecture

- **Name the parts first,** then follow one request from start to finish.
- Show: app and sign-in → orchestrator → retrieval or tools → model → checks → response, plus the background loops (ingestion, evaluation).
- **Put the permission check in the first diagram,** not a later slide.
- Say what's synchronous vs queued, what's cached, and where state lives.

### 5. Deep dive

Pick the riskiest part and explain how it works, how it fails, and how it recovers. Examples: the permission filter in retrieval, the router between models, refunds that must happen once.

### 6. Security and privacy

One rule: **the model suggests, code decides.** Answer the [five security questions](#security-five-questions), and design so a fooled model can't do much harm.

### 7. Evaluation

Name the task, the test set, the metrics and the launch bar, set before you see results. "We'll measure accuracy" isn't an answer. See [Evaluation](#evaluation).

### 8. Cost, latency, reliability

- **Cost:** requests a day × tokens per request × price. Being within 10× with stated assumptions is the bar. Compare cost per **completed task**, not per token.
- **Latency:** a budget per step that adds up to the target.
- **Reliability:** what happens when the model, a tool or the index is down. Degrade features, never correctness.

### 9. Rollout and trade-offs

- Ship small first: read-only, one team, traces and 100 test cases. Add actions one at a time.
- Stages: offline test → shadow → assist → limited live → full.
- Name two or three trade-offs: what you gave up and when you'd revisit.
- Say what you would **not** build yet: "No router until we have traffic data."

## How to talk through it

**Open** without architecture:

> "Before I design anything, I'd like to understand the workflow and what success looks like. I'll ask a few questions, state my assumptions, then walk through a design. Stop me wherever you want more depth."

**Make each decision in four parts: choice, reason, cost, trigger to change.**

> "I'd start with hybrid search. People search for exact policy codes as well as ideas. The cost is a second index. If tests show keyword search adds nothing, I'd remove it."

**No whiteboard?** Name the parts, follow one request, stop at the risky step, then check in: "Deeper there, or move to evaluation?"

**Don't know?** Say what you know, what you don't, and how you'd find out. Guessing with confidence is worse than a clear gap.

**Close** with a small first step and what you'd leave out:

> "In two weeks I'd ship a read-only version to one team, with tracing and 100 test cases. Over the quarter I'd add actions one at a time. I wouldn't build routing or multiple agents yet: nothing shows we need them."

## Choosing an approach

| Approach | Use it when | Don't use it to |
|---|---|---|
| **Plain code** | Rules are known and fixed | Understand free text |
| **Prompt only** | Everything needed fits in the request | Answer from private or changing data |
| **RAG** | Answers live in documents that change | Fetch live values like a balance |
| **Tools** | You need live data or an action | Search thousands of documents by meaning |
| **Workflow** | The steps are known in advance | Handle paths that change case by case |
| **Agent** | The path changes from case to case | Run a process you could draw as a flowchart |
| **Fine-tuning** | You need a consistent style, format or narrow skill, and have good examples | Add facts that change |

Most real systems are a fixed workflow with one or two steps where a model decides.

**Choosing a model:**

1. Write 50 to 200 real test cases.
2. Run a strong model to see if the task is possible.
3. Run cheaper models on the same cases. Pick the cheapest that passes.
4. Route to a larger model only the cases that need it, if a test shows you can tell them apart.

**API or self-hosted?**

| | Provider API | Self-hosted open model |
|---|---|---|
| Start | Days | Weeks or more |
| Data | Leaves your network, under contract | Can stay inside |
| Cost | Grows with use | Mostly fixed, needs steady high volume |
| Control | Provider sets limits and retires versions | You choose versions and speed |
| Team effort | Low | GPUs, scaling, upgrades, on-call |

Start with an API unless data rules, volume or speed rule it out. Pin versions, keep a tested fallback, and rerun the test set before every upgrade.

**Every agent needs limits:** maximum steps, a time limit, a token or money budget, only the tools this task needs, and a clear handoff to a person.

## Security: five questions

| Question | A good answer includes |
|---|---|
| Who is asking? | Company sign-in. Identity from the session, never from chat text |
| What can they see? | Permissions applied **before** data reaches the model |
| What can they do? | Each tool checks authorization on its own side |
| Where does the data go? | Region, provider, retention, and whether it's used for training |
| Can we show what happened? | Who asked, what was read, what was done, who approved |

**Prompt injection** is text that tries to give the model new instructions, from the user or hidden in a document, email, web page or tool result. No filter catches all of it, so limit the damage:

- **Least privilege:** only the tools and data this task needs.
- **Policy check in code:** a bad request is refused even if the model believes it.
- **Human approval** for costly or irreversible actions.
- **Label outside text as data,** not instructions.
- **Limit where data can go,** so a fooled agent can't send it out.

The riskiest mix is **private data + untrusted text + a way to send data out** in one agent. Remove at least one.

**Also:** take the tenant ID from the session and enforce it in the database, index, files, caches and logs. Mask personal data before logging, set retention, and make deletion reach indexes and caches. Bring in privacy and legal early, and say what you'd ask them.

## Evaluation

**Build it in five steps:** define a checkable task → collect 50 to 200 real cases (common, rare, unanswerable) → have experts write the right answers → measure each part separately → set the launch bar before seeing results.

| Level | Question | Example metrics |
|---|---|---|
| Component | Did each part work? | Retrieval recall@k, right tool with right inputs |
| Task | Did the user get the right result? | Correct answer, correct final state in the system |
| Safety | Did it do something it shouldn't? | Data leaks, actions without approval: zero in tests |
| Operations | Can we run it? | p50 and p95 latency, cost per completed task, error rate |
| Business | Did it matter? | Handling time, repeat contacts, adoption |

- **For agents, check the final state, not the final message.** An agent can say "refund issued" when none exists.
- **Groundedness isn't correctness.** An answer can match an out-of-date source perfectly.
- **Model as judge:** short rubric, pass or fail on one thing at a time, compare with human grades on a sample. If code can check it (totals, dates, IDs), use code.

**How many cases?** Zero failures in *n* cases still allows a true failure rate up to about **3 / n** (95% confidence):

| Zero failures in | True rate could be up to |
|---|---|
| 100 cases | 3% |
| 300 cases | 1% |
| 3,000 cases | 0.1% |

So "no leaks in 50 tests" proves little. For critical rules, use controls in code and test them directly.

**After launch:** review a random sample weekly, turn each real failure into a test, rerun the set before any prompt, model or index change, and keep a hidden test set nobody tunes against.

## Building blocks

Most AI systems use the same parts. Name what each is for, and leave out what you don't need.

| Block | Job | Decision to explain | If it fails |
|---|---|---|---|
| **Orchestrator** | Runs the steps, holds state, applies limits | Where state lives, so a restart continues | Resume from the last saved step |
| **Context builder** | Chooses what the model sees, within a token budget | What's dropped first | Smaller, fixed context |
| **Model gateway** | One place for keys, quotas, fallback, cost tracking | Which fallback, and how it was tested | Run several copies |
| **Router** | Sends each request to a suitable model or flow | How wrong routing is detected | Send to the stronger model |
| **Retrieval service** | Finds passages this user may read | Where the permission filter runs | Decline, or plain search results |
| **Tool gateway** | Adds identity, checks inputs, calls systems | Which fields the model may never supply | Stop writes, reads continue |
| **Policy check** | Allows, denies or asks for approval | Which rules are in code | **Deny** |
| **Output checks** | Validates format, sources, numbers | What blocks vs what flags | Block high-risk answers |
| **Caches** | Reuses prompts, results, answers | What's in the cache key: user, permissions, version | Run without, more slowly |
| **Human review queue** | Handles risky and unclear cases | Who staffs it, how fast | Requests wait, never auto-approved |
| **Traces and evaluation** | Records each step and cost, tests each change | What's masked, what blocks a release | Don't release |

**Caches:** start with the provider's prompt cache, which doesn't change answers. Exact-match caches can leak one user's answer to another. Semantic caches can return a "similar" question's wrong answer (2024 vs 2025), so avoid them for anything personal, numeric or dated.

**Build in this order:** one model, one prompt, traces and a small test set → retrieval or tools → policy checks before private data or actions → human review before automatic decisions → router, caches and a second model when cost or load justify them.

## Talking to executives

Give **problem, change, result, risk, ask**, in one minute:

> "Your service team spends most of its day on order status and returns. An assistant would handle the simple ones and pass the rest with a summary. In the pilot we want handling time down 30%. The main risk is a wrong refund, so anything over $100 needs a person. I'm asking for one region and eight weeks."

| Instead of | Say |
|---|---|
| "RAG with a reranker" | "It looks up your documents and shows its source" |
| "Hallucination" | "It can state something wrong with confidence" |
| "P95 latency is 4 seconds" | "19 out of 20 answers arrive within 4 seconds" |
| "Idempotent writes" | "If we retry, the customer is still refunded once" |

| Objection | Reply |
|---|---|
| "A competitor says 99% accurate." | "On which task and whose data? Let's run both on 100 of your cases." |
| "Can you guarantee no mistakes?" | "No. I can show how often, which mistakes can't go through, and who catches the rest." |
| "It costs too much." | "Let's compare cost per finished task with today's. If it doesn't win, we shouldn't do it." |
| "Legal will never approve." | "Let's bring them in this week. Which data worries them most? We may start without it." |

**Value:** start from today's volume, time and cost, estimate the change, subtract running costs including reviewers. "Hours saved" is money only if the time is reused or hiring slows.

## What interviewers grade

Score yourself 1 to 5 after each practice run. Score = sum of (score ÷ 5 × weight).

| Area | Weight | 1 | 3 | 5 |
|---|---|---|---|---|
| Discovery | 15% | Jumped to a solution | Sensible questions | Questions changed the design |
| Requirements | 10% | None stated | Some numbers | Clear scope, sizes, exclusions |
| Architecture | 20% | A list of products | A complete flow | Every part has a reason |
| Technical depth | 15% | Buzzwords | One part explained well | How it fails and recovers |
| Security | 10% | Not mentioned | When asked | In the first design |
| Evaluation | 15% | "We'll test it" | Named metrics | Test set, launch bar, monitoring |
| Cost and reliability | 10% | Not mentioned | Rough estimate | Estimate, main driver, how to lower it |
| Communication | 5% | Hard to follow | Clear | Concise, checks in often |

After each run, write three lines: what I'd say differently, the question I couldn't answer, the area to practise next.

## Red flags

- Naming products in the first minute, before asking about the workflow.
- An agent, or several, by default for a problem a workflow solves.
- Treating the model as always right: no evaluation, no fallback, no "when it's wrong" path.
- Fine-tuning to add facts that change.
- No numbers: no volume, tokens, cost or latency budget.
- Security as the last slide, or one search index with no permission filter.
- No mention of prompt injection when the system reads outside text or takes actions.
- Treating a model judge as free and always right.
- Listing every option instead of picking one and saying what you gave up.
- Talking for ten minutes without checking in.

## Practice

1. Pick a [case study](../README.md#the-seven-cases). Read only the question, set a timer, and answer out loud using the 9 steps.
2. Compare with the walk-through.
3. Drill the [follow-up questions](follow-up-questions.md): cost, open or closed models, safe retries and more.
4. Need a refresher? Review the [AI basics](../ai-basics/README.md).
5. Write your own case with the [case study template](case-study-template.md).
