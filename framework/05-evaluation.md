# 5. Evaluation

"It looks good in the demo" is not a launch decision. An evaluation tells you whether the system is good enough, and where it breaks.

## Build it in five steps

1. **Define the task.** "Answer policy questions" is too broad. "Give the right parental leave entitlement, with a source" can be checked.
2. **Collect real cases.** Start with 50 to 200. Include common, rare and unanswerable ones.
3. **Write down the right answer.** Use people who do the job. Where two experts disagree, fix the instructions first.
4. **Measure each part separately.** Otherwise you can't tell what to fix.
5. **Set the launch bar before you see results.** It keeps you honest.

## What to measure

| Level | Question | Example metrics |
|---|---|---|
| Part | Did each component work? | Was the right document retrieved? Was the right tool called with the right inputs? |
| Task | Did the user get the right result? | Correct answer, correct final state in the system |
| Safety | Did it do something it shouldn't? | Data shown to the wrong person, actions without approval |
| Operations | Can we run it? | Response time, cost per completed task, error rate |
| Business | Did it matter? | Handling time, repeat contacts, adoption |

For agents, check the **final state**, not the final message. An agent can say "refund issued" when no refund exists.

### Metrics by component

Pick two or three per layer. Measuring everything hides what matters.

| Layer | Metrics | Plain meaning |
|---|---|---|
| Retrieval | Recall@K | Share of the relevant passages that appear in the top K |
| | Precision@K | Share of the top K that are relevant |
| | MRR, nDCG | Whether relevant passages are near the top |
| Answer | Correctness, completeness | Is it right, and is anything missing? |
| | Groundedness | Is every claim supported by the passages provided? |
| Sources | Citation accuracy, coverage | Do sources support the claims, and does each claim have one? |
| Agent choices | Tool selection, argument accuracy | Right tool, right inputs |
| Agent run | Steps, repeated calls, recovery | Did it work efficiently and cope with errors? |
| Security | Data leaks, unauthorized actions | Should be zero in tests |
| Speed | Time to first token, P50 and P95 | Typical wait, and the wait that 1 in 20 users exceed |
| Reliability | Timeouts, error rate, availability | Does it work when needed? |
| Cost | Cost per completed task | What one good result costs |
| Business | Adoption, resolution time, satisfaction | Did the work improve? |

**Groundedness is not correctness.** An answer can match its source perfectly when the source is out of date.

## Using a model as a judge

A model can grade free text at scale. Treat it like a new colleague whose work you check:

- Give it a short rubric with clear pass and fail examples.
- Ask for pass or fail on one thing at a time. A 1-to-10 score is hard to act on.
- Compare it with human grades on a sample. Report how often they agree, and look at passes and failures separately.
- Check again when you change the judge model or the rubric.

If plain code can check it, use code. Totals, dates, IDs and formats don't need a judge.

## How many cases do you need?

Small tests hide rare failures. If you see **zero** failures in *n* independent cases, the true failure rate could still be as high as about **3 / n** (with 95% confidence).

| Zero failures in | True rate could still be up to about |
|---|---|
| 30 cases | 10% |
| 100 cases | 3% |
| 300 cases | 1% |
| 3,000 cases | 0.1% |

So "no leaks in 50 tests" does not show that leaks are rare. For critical rules, use controls in code and test those directly.

## After launch

- Review a random sample each week, as well as the complaints.
- Turn each real failure into a test case.
- Run the full test set before any change to the prompt, model, index or tools.
- Keep a hidden test set that nobody tunes against.
- Watch for drift: new topics, new document types, a changed model version.

## Launch in stages

| Stage | Who sees it | Move on when |
|---|---|---|
| Offline test | Nobody | It passes the launch bar |
| Shadow | Runs beside the current process, output hidden | Results match or beat the current process |
| Assist | Staff see it and make the decision | People accept most suggestions and errors are low |
| Limited live | A small share of real traffic | Metrics hold for an agreed period |
| Full | Everyone | Keep monitoring, and keep the rollback ready |
