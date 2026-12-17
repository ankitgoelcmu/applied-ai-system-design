# 6. Talking to executives

Executives decide on outcomes, risk and cost. Give them those first, and the technology only if they ask.

## The one-minute version

Use this order: **problem, change, result, risk, ask.**

> "Your service team spends most of its day on order status and returns. We'd let an assistant handle the simple ones and pass the rest to your team with a summary. In the pilot we want handling time down 30%. The main risk is a wrong refund, so anything over $100 needs a person. I'm asking for one region and eight weeks."

## Say it in plain words

| Instead of | Say |
|---|---|
| "RAG with a reranker" | "It looks up your own documents and shows its source" |
| "Hallucination" | "It can state something wrong with confidence" |
| "Context window" | "How much it can read at once" |
| "P95 latency is 4 seconds" | "19 out of 20 answers arrive within 4 seconds" |
| "Idempotent writes" | "If we retry, the customer is still refunded only once" |

## Making the value case

1. Start from today's baseline: volume, time and cost.
2. Estimate the change, and say it is an estimate.
3. Subtract the running cost, including people who review the output.
4. Say what would have to be true for the numbers to hold.

Be careful with "hours saved". It becomes money only if the time is used for something else, or if hiring slows. Say which one you mean.

## Handling objections

Listen, confirm, answer honestly, then propose a next step.

| Objection | A useful reply |
|---|---|
| "A competitor says theirs is 99% accurate." | "On which task, and whose data? Let's run both on 100 of your real cases and compare." |
| "Can you guarantee it won't make mistakes?" | "No. I can show you how often it does, which mistakes can't go through, and who catches the rest." |
| "This costs too much." | "Let's look at cost per finished task next to today's cost. If it doesn't beat that, we shouldn't do it." |
| "We want it live next month." | "We can have a read-only pilot next month. Letting it issue refunds needs the test results first." |
| "Legal will never approve this." | "Let's bring them in this week. Which data worries them most? We may be able to start without it." |

## Saying no

Give the reason, and offer a route to what they need.

> "I wouldn't let it close accounts on day one. We can't undo that. I'd have it prepare the case for a person, measure how often they agree, and revisit in 60 days."

## Talking about your own work

Keep each story to about two minutes: **situation, your decision, result, what you learned.**

- Say "I" for what you did and "the team" for what others did.
- Give one number, and say how it was measured.
- Include something that went wrong and what you changed.
- Leave out customer names and confidential details.
