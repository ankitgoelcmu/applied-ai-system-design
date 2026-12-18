# Applied AI System Design

A system design framework and seven worked case studies for enterprise AI. Design only: requirements, architecture, trade-offs, security, evaluation, cost and rollout.

**For:** Applied AI Architect, AI Solutions Architect, Forward Deployed Engineer and AI Customer Engineer interviews, and real design reviews.

**Read the blog post:** [How to Answer an AI System Design Interview Question](https://ankitgoelcmu.medium.com/how-to-answer-an-ai-system-design-interview-question-574fe4016e47) is the short version, with one full example.

## Start here

1. Read the [interview framework](framework/01-interview-framework.md). It takes about 10 minutes.
2. Pick a case below. Read only the question, then set a timer and answer out loud.
3. Compare your answer with the walk-through.
4. Practise the [follow-up questions](framework/08-follow-up-questions.md).
5. Score yourself with the [scorecard](framework/07-scorecard.md).

Need a refresher first? Review the [AI basics](ai-basics/README.md): 140 questions on generative AI, RAG, agents, LLMs, MCP, vector databases and prompt engineering.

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

| Guide | Use it to |
|---|---|
| [1. Interview framework](framework/01-interview-framework.md) | Structure a 30- or 60-minute design discussion |
| [2. Customer discovery](framework/02-customer-discovery.md) | Turn a vague request into a problem you can design for |
| [3. Choosing an approach](framework/03-choosing-an-approach.md) | Decide between a prompt, RAG, tools, an agent and fine-tuning |
| [4. Security and privacy](framework/04-security-and-privacy.md) | Cover identity, access, data handling and prompt injection |
| [5. Evaluation](framework/05-evaluation.md) | Define "good" and prove the system meets it |
| [6. Talking to executives](framework/06-talking-to-executives.md) | Explain value, handle objections and say no well |
| [7. Scorecard](framework/07-scorecard.md) | Grade a practice run |
| [8. Follow-up questions](framework/08-follow-up-questions.md) | Prepare for thirteen common questions, including cost, open or closed models, and safe retries |
| [9. Building blocks](framework/09-building-blocks.md) | Assemble an architecture from twelve common parts |
| [Case study template](framework/case-study-template.md) | Write your own case |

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
