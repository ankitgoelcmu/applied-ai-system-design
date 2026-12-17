# 8. Common follow-up questions

These come up in almost any AI design discussion. Give the **headline first**, then the reasons.

| # | Question |
|---|---|
| 1 | [Why not use an agent for everything?](#1-why-not-use-an-agent-for-everything) |
| 2 | [Why not use the largest model?](#2-why-not-use-the-largest-model) |
| 3 | [What if the model API is unavailable?](#3-what-if-the-model-api-is-unavailable) |
| 4 | [How would you handle 100,000 users?](#4-how-would-you-handle-100000-users) |
| 5 | [What if RAG returns irrelevant documents?](#5-what-if-rag-returns-irrelevant-documents) |
| 6 | [How do you prevent infinite loops?](#6-how-do-you-prevent-infinite-loops) |
| 7 | [How do you change the prompt or model safely?](#7-how-do-you-change-the-prompt-or-model-safely) |
| 8 | [How do you optimize cost?](#8-how-do-you-optimize-cost) |
| 9 | [When would you fine-tune?](#9-when-would-you-fine-tune) |
| 10 | [Build or buy?](#10-build-or-buy) |
| 11 | [The assistant is too slow. How do you troubleshoot it?](#11-the-assistant-is-too-slow-how-do-you-troubleshoot-it) |
| 12 | [Open or closed model: how do you choose?](#12-open-or-closed-model-how-do-you-choose) |
| 13 | [How do you stop a retry from refunding twice?](#13-how-do-you-stop-a-retry-from-refunding-twice) |

## 1. Why not use an agent for everything?

> "Most requests don't need one. Agents are slower, cost more and are harder to predict."

- A lookup takes one step. A fixed flow does it faster and more reliably.
- Use an agent when the next step depends on the last result.
- Errors add up. If each step works 95% of the time and failures are independent, ten steps all work only about 60% of the time.

**Would change my mind:** tests showing that fixed flows fail on many real requests.

## 2. Why not use the largest model?

> "I'd start with it to prove the task is possible. Then I'd move traffic to the cheapest model that passes the same tests."

- Larger models usually cost more and respond more slowly.
- Simple requests rarely need them.
- Routing adds a part that can fail, so test the router too.

**Would change my mind:** smaller models failing the launch bar, or volume too low for the saving to matter.

## 3. What if the model API is unavailable?

> "Retry briefly, fall back, then hand off. Never leave the user stuck."

| Stage | Response |
|---|---|
| Short error | Retry with increasing waits, up to a time limit |
| Repeated errors | Stop calling for a while (a circuit breaker), and use a second model or region |
| Both are down | Reduced mode: plain search, simple forms or menus |
| Reduced mode isn't enough | Human queue, with an honest message |

Run the full test set on the fallback model **before** you need it. Prompts often behave differently on another model.

## 4. How would you handle 100,000 users?

> "The app servers scale out easily. The real limits are model rate limits, the systems behind the tools, and cost."

Start with how many are active at once:

| Item | Arithmetic | Result |
|---|---|---|
| Active at peak (assume 1%) | 100,000 × 1% | 1,000 chats |
| Model calls | 1,000 × 2 per minute | 2,000 per minute |
| Input tokens | 2,000 × 5,000 | 10M per minute |

- Agree on that token rate with the provider early.
- Keep servers stateless and store sessions separately.
- Protect older systems with rate limits and queues. They often fail first.
- Cache public answers. Never share private ones between users.
- Load-test the whole path, then release in stages.

## 5. What if RAG returns irrelevant documents?

> "First find out whether retrieval or the answer is the problem. Then fix that part."

Check whether the right passage was in the top results. If it wasn't, try these in order:

1. **Clean the data:** remove old and duplicate documents.
2. **Filter:** product, region, current version.
3. **Search by keyword and meaning together,** so exact codes match.
4. **Split documents better,** and keep tables and sections whole.
5. **Rerank** the candidates.
6. **Rewrite vague questions,** or ask the user.

Meanwhile, the assistant should decline when nothing relevant is found. Re-run the retrieval test after each change.

## 6. How do you prevent infinite loops?

> "With hard limits in code, not instructions in the prompt."

- Limit steps, time and tokens for each task.
- Stop when the same call is made with the same inputs and nothing has changed.
- Limit retries for each tool.
- Give every change a request key, so a loop can't repeat it.
- When a limit is reached, hand off with the work so far. Never report success.
- Test with tools that fail on purpose.

## 7. How do you change the prompt or model safely?

> "I treat it like a code release: version it, test it, release it slowly and keep a way back."

1. Version the prompt, model, tools and index together.
2. Run the full test set, and compare with the current version case by case.
3. Run the new version in shadow on real traffic.
4. Release to 5%, then 25%, then everyone.
5. Roll back if quality, safety or cost crosses an agreed limit.

Pin the model version where the provider allows it, so behaviour doesn't change without you knowing.

## 8. How do you optimize cost?

> "I'd find where the money goes first. In a multi-step assistant, it's often the same input sent again and again. Then I'd make one change at a time and re-run the tests."

**Try these in order.** The first ones carry the least risk to quality.

| Option | How it saves | Watch for |
|---|---|---|
| 1. Skip the model | Fixed lookups and menus use no tokens | Requests that only look simple |
| 2. Cache the fixed part of the prompt | Repeated input is billed at a lower rate | Put fixed text first. Some providers charge extra to store it |
| 3. Send less context | Fewer passages, shorter history, smaller tool results | Missing evidence |
| 4. Use fewer steps | Each agent step sends the history again | Skipped checks |
| 5. Limit output | Output tokens usually cost more than input | Answers cut short |
| 6. Use a smaller model for simple requests | Lower price per token | Wrong routing |
| 7. Process in batches | Many providers discount work that can wait | Not for live chat |
| 8. Self-host | Replaces a per-token price with a mostly fixed cost | Needs steady, high use. See [question 12](#12-open-or-closed-model-how-do-you-choose) |

**Worked example:** the [retail assistant](../case-studies/04-retail-service-agent.md#9-cost-and-latency) makes 12 model calls per chat, at the [placeholder prices](../README.md#about-the-numbers). Assume 3,500 of the 5,000 input tokens never change, and cached input costs 10% of the normal price.

| Change | Average cost per chat | Total saving |
|---|---|---|
| Starting point | $0.069 | |
| Cache the fixed 3,500 tokens | $0.034 | 50% |
| Also answer order status (45% of chats) without a model | $0.019 | 73% |

Neither change needs a smaller model. The example ignores cache storage fees and assumes every chat costs the same.

**Keep it under control:** set a budget for each task, team and customer. Alert on cost per **completed** task. A cheaper system that fails more often may cost more overall.

## 9. When would you fine-tune?

> "When the gap is in behaviour, not knowledge, and prompting hasn't closed it."

- **Good reasons:** a consistent format, a narrow classification task, or matching a large model's quality with a smaller one.
- **Poor reasons:** adding facts that change, enforcing access rules, or fixing bad retrieval.
- **Before starting:** you need good labelled examples, a test set and an owner who will retrain it.

## 10. Build or buy?

> "Buy what is common. Build what is specific to how this company works."

| Usually buy | Usually build |
|---|---|
| Models, search engine, sign-in, logging | Business rules, integrations, test cases |

Ask about data handling, exit cost, how it fits their access rules, and who supports it at night. Run the same test set on each option.

## 11. The assistant is too slow. How do you troubleshoot it?

> "I'd measure before changing anything. I'd trace one request from start to finish, find the slowest step, and fix that. It often isn't the model."

**First, clarify.** Slow for everyone or some users? Always, or at peak? Slow to start, or slow to finish? What changed recently?

**Then, trace each step.** Compare the typical request (P50) with the slow ones (P95). An example:

| Step | P50 | P95 |
|---|---|---|
| Sign-in | 50 ms | 80 ms |
| Retrieval and reranking | 300 ms | 500 ms |
| Order system call | 400 ms | **6,000 ms** |
| Model | 1,500 ms | 2,200 ms |

Here a smaller model would barely help the slow requests. The order system is the problem.

**Then, fix the slowest step:**

| What the trace shows | Try |
|---|---|
| Long input | Send fewer passages, shorten history, cache the fixed part |
| Slow search | Check the index, filters and number of candidates |
| Slow reranking | Fewer candidates, or a faster reranker |
| Slow model | Shorter answers, a smaller model that passes the tests, reserved capacity |
| Too many model calls | Merge steps, or replace an agent with a fixed flow |
| Slow business system | Run independent calls in parallel, cache safe reads, set time limits |
| Waiting or rate-limit errors | Control concurrency, raise quotas, queue work that can wait |
| Total time is fine, but it feels slow | Stream the answer, and show progress |

**Finally, prove it.** Compare before and after on the same traffic. Check that quality, errors and cost still meet the bar.

## 12. Open or closed model: how do you choose?

> "I'd choose on data rules, quality on our own tests, and total cost. I'd usually start with a closed model through an API to prove the use case, unless data can't leave the customer's environment."

Two separate choices often get mixed up:

- **The model:** closed (only the provider has the weights) or open-weight (you can download it).
- **Where it runs:** a provider's API, your cloud account or your own hardware.

An open-weight model can also be used through a provider's API. Open doesn't have to mean self-hosted.

| | Closed model | Open-weight model |
|---|---|---|
| **Quality** | Often strongest on the hardest tasks | Can be enough for narrow tasks. Test it |
| **Data control** | Sent to a provider, under contract terms | Can stay fully inside your environment |
| **Cost** | Pay per token | Pay per token through a host, or a mostly fixed cost if self-hosted |
| **Customization** | Limited to what the provider offers | Full fine-tuning and control of serving |
| **Version control** | Provider can retire a version | You keep the version as long as you want |
| **Operations** | Provider runs it | You run GPUs, scaling, security fixes and on-call, if self-hosted |
| **Lock-in** | Higher | Lower, but prompts and tuning still need rework |
| **Legal** | Contract and usage terms | Licences differ. Some limit commercial use |

**Choose closed when** you need to start fast, use is low or uneven, or the task needs the strongest model.

**Choose open-weight when** data must stay inside, you need deep customization, or a smaller model passes your tests at high, steady volume.

**Use both when** requests vary. For example, an open model handles sensitive or simple work, and a closed model handles hard cases that are allowed to leave.

**Check the cost claim.** Take the [knowledge assistant](../case-studies/01-enterprise-rag-assistant.md#9-cost-and-latency), and assume a GPU server costs $3 an hour, with two for reliability:

| Item | Arithmetic | Per month |
|---|---|---|
| API | 880,000 questions × $0.007 | $6,160 |
| Two GPU servers | 2 × $3 × 730 hours | $4,380 |
| Difference | | $1,780 |

Self-hosting looks cheaper, but $1,780 a month won't pay for the people who run it. You would also need to show that two servers can handle the peak. At this size, choose it for **data control**, not for savings.

## 13. How do you stop a retry from refunding twice?

> "I treat a timeout as 'unknown', not 'failed'. Each refund gets one unique key, saved before the first attempt. Every retry uses the same key, so the refund service can ignore repeats."

An operation is **idempotent** if doing it twice has the same effect as doing it once. Reads usually are. Refunds, bookings, emails and new tickets are not, unless you design them to be.

**Why agents make this harder:** a model that sees a timeout may simply call the tool again. It may also change the amount or start a new request. So the retry rules belong in code, not in the prompt.

```mermaid
stateDiagram-v2
    [*] --> Pending: save key and amount
    Pending --> Confirmed: provider says done
    Pending --> Failed: provider clearly refuses
    Pending --> Unknown: timeout or lost reply
    Unknown --> Confirmed: check or retry with same key
    Unknown --> Failed: check shows it was refused
    Unknown --> Review: still unclear
    Confirmed --> [*]
    Failed --> [*]
    Review --> [*]
```

**Design rules**

| Rule | Prevents |
|---|---|
| Code creates the key, never the model | A new key on each retry |
| Save the key and details **before** calling the provider | Losing track after a crash |
| Reject the same key with different details | Changing the amount on a retry |
| Allow only one record per key in the database | Two servers sending the same refund at once |
| Pass the key on to the payment provider | A duplicate further down the line |
| Limit total refunds per item | A second request in a new chat, with a new key |
| Compare records with the provider every day | Errors that the other rules missed |

The key stops a repeated **attempt**. The limit per item stops a repeated **request**. You need both.

**Follow-ups to expect**

- **What if the provider doesn't support keys?** Look up the refund before trying again. If the result is unclear, send it to a person. Don't retry blindly.
- **How long do you keep keys?** Longer than any retry could happen, including queued jobs. Check how long the provider remembers them too.
- **What does the customer see?** "Your refund is being confirmed." Never say "done" while the state is unknown.
- **What if a task has several writes?** Give each step its own key and save progress after each one. If a later step fails, continue from there or run a planned undo step.
- **How do you test it?** Drop the reply **after** the refund succeeds, then check that the payment records show exactly one refund.

The [retail case](../case-studies/04-retail-service-agent.md#refund-once-and-only-once) shows this step by step.
