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
| 8 | [How do you cut cost by half?](#8-how-do-you-cut-cost-by-half) |
| 9 | [When would you fine-tune?](#9-when-would-you-fine-tune) |
| 10 | [Build or buy?](#10-build-or-buy) |
| 11 | [The assistant is too slow. How do you troubleshoot it?](#11-the-assistant-is-too-slow-how-do-you-troubleshoot-it) |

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

## 8. How do you cut cost by half?

> "I'd find where the tokens go first. It's usually repeated input, not output."

| Option | Best when | Watch for |
|---|---|---|
| Cache the fixed part of the prompt | Long instructions, many turns | Changing text placed too early in the prompt |
| Send less context | Many passages or a long history | Lower quality. Re-test |
| Use fewer steps | Agents that look up the same thing twice | Missing evidence |
| Send simple requests to a smaller model | A clear mix of easy and hard | Wrong routing |
| Process in batches | Work that can wait | Longer delays |

Track cost per **completed** task. A cheaper system that fails more often may cost more overall.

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
