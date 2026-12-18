# Applied AI System Design

A system design framework, seven worked case studies and 140 AI basics review questions for enterprise AI. Design only: requirements, architecture, trade-offs, security, evaluation, cost and rollout.

**For:** Applied AI Architect, AI Solutions Architect, Forward Deployed Engineer and AI Customer Engineer interviews, and real design reviews.

**Read the blog post:** [How to Answer an AI System Design Interview Question](https://ankitgoelcmu.medium.com/how-to-answer-an-ai-system-design-interview-question-574fe4016e47) is the short version, with one full example.

**More on agentic AI:** [my Medium blog](https://medium.com/@ankitgoelcmu) explains the agentic AI concepts behind these designs.

**Brush up on the basics:** [140 AI basics questions](ai-basics/README.md) with short answers, on generative AI, RAG, agents, LLMs, MCP, vector databases and prompt engineering.

## Start here

1. Read the [framework](framework/README.md). It's one page and takes about 10 minutes.
2. Pick a case below. Read only the question, then set a timer and answer out loud.
3. Compare your answer with the walk-through.
4. Practise the [follow-up questions](framework/follow-up-questions.md).
5. Score yourself with the [scorecard](framework/README.md#what-interviewers-grade).

## The seven cases

| # | Case | Domain | The hard part |
|---|---|---|---|
| 1 | [Enterprise knowledge assistant](case-studies/01-enterprise-rag-assistant.md) | RAG | Showing each person only what they are allowed to see |
| 2 | [Employee assistant with live tools](case-studies/02-live-tools-assistant.md) | IT and HR | Acting as the user, with the user's permissions |
| 3 | [Financial research assistant](case-studies/03-financial-research-assistant.md) | Finance | Getting every number right, and proving it |
| 4 | [Retail customer service assistant](case-studies/04-retail-service-agent.md) | Retail | Moving money once, and only once |
| 5 | [Security alert investigation agent](case-studies/05-soc-investigation-agent.md) | Security | Reading data that an attacker wrote |
| 6 | [Insurance claims assistant at scale](case-studies/06-insurance-claims-routing.md) | Insurance | Using the expensive model only where it changes the answer, inside 5 seconds |
| 7 | [Document processing with hybrid extraction](case-studies/07-document-processing.md) | Documents and operations | Getting every critical field right, and knowing when not to trust it |

New to this? Do them in order. Each case adds a new problem to the ones before it.

**Every case covers:** headline answer · discovery · sizing · requirements · approach · architecture diagram · component deep dives · security · evaluation · cost and latency · failure modes · scaling and operations · rollout · trade-offs · two-minute answer · follow-ups · common mistakes

## The framework

**[One page](framework/README.md):** how AI design differs from classic system design · the 9-step answer with timings · how to talk through it · choosing an approach · five security questions · evaluation · building blocks · talking to executives · what interviewers grade · red flags.

Also: [13 follow-up questions](framework/follow-up-questions.md) with model answers, and a [case study template](framework/case-study-template.md) to write your own.

## About the numbers

- **The customers are fictional.** The cases are original practice problems, not questions taken from any company's interviews.
- **Volumes and targets are assumptions.** They show how to reason about size and cost. They are not benchmark results.
- **Model prices are round placeholders.** Replace them with your provider's current prices.

| Placeholder | Input, per 1M tokens | Output, per 1M tokens |
|---|---|---|
| Standard model | $1 | $5 |
| Large model | $3 | $15 |

## Related work

- [agentic-ai](https://github.com/ankitgoelcmu/agentic-ai): agent patterns and end-to-end projects in code
- [faultline-agent](https://github.com/ankitgoelcmu/faultline-agent): what happens to agents when tools fail or return hostile text
- [Articles on Medium](https://medium.com/@ankitgoelcmu): evaluation, context engineering, agent security and inference

## License

Written by [Ankit Goel](https://github.com/ankitgoelcmu). Shared under [CC BY 4.0](LICENSE): use it and adapt it, with credit.
