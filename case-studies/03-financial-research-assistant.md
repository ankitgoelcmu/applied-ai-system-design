# Case 3: Financial research assistant

> **The question.** "Our 300 analysts spend hours reading company filings and earnings calls. We want an AI assistant that answers questions like 'How did operating margin change, and why?' But if a number is wrong, we have a serious problem. What would you build?"

**Domain:** Finance · **The hard part:** getting every number right, and proving it

## Headline

> "I'd split each question in two. Numbers come from structured data, and code does the math. Explanations come from filings, with quotes. Before an analyst sees the answer, code checks that every number has a source. For this customer, no answer is better than a wrong one."

Say this first, then ask your discovery questions.

## 1. Discovery

| Ask | Assumed answer | What it changes |
|---|---|---|
| What do analysts do with the answer? | It goes into models and client notes | Every number needs a source |
| Which sources? | Public filings, call transcripts, our own research | Two access levels |
| Does it give investment advice? | No. It supports analysts | Scope and wording |
| Are some teams kept apart? | Yes, deal teams hold confidential information | Strict separation between groups |
| What records must you keep? | Compliance sets the rules | Logging and retention, agreed with them |

## 2. Scope and size

**In scope:** facts, comparisons and summaries for public companies, with sources. **Out of scope:** recommendations, price targets and trading.

| Item | Arithmetic | Result |
|---|---|---|
| Questions per day | 300 analysts × 20 | 6,000 |
| Peak (earnings season, assume 5×) | 6,000 × 5 | 30,000 per day |
| Companies covered | | 5,000 |

Volume is low and the cost of an error is high. So spend more on each answer, and check it.

## 3. Requirements

**Functional**

- Look up and compare reported figures
- Explain changes using filings and call transcripts
- Link each number and claim to its source
- Show the period, unit and filing date used
- Say when something isn't disclosed

**Non-functional**

| Area | Target |
|---|---|
| Load | 6,000 questions a day, 30,000 in earnings season |
| Speed | Figures within 3 seconds, full answer within 15 |
| Accuracy | 99% of numbers correct on the test set |
| Freshness | New filings available within 30 minutes |
| Separation | No access across information barriers |
| Records | Question, sources, versions and answer kept as compliance requires |

## 4. Approach

**Choice:** split the question by type of fact.

| Part of the question | Source | Method |
|---|---|---|
| "How much did margin change?" | Structured financial data | Database query, then code does the math |
| "Why did it change?" | Filings and transcripts | RAG with quotes |
| "Write it up" | The two results above | Model |

**The model never does arithmetic and never recalls a number from memory.** It picks the figures and explains them. Code calculates.

**Rejected:** RAG over filings for everything. Numbers sit in tables with units and footnotes, and text search can easily return the wrong year or the wrong row.

## 5. High-level architecture

```mermaid
flowchart TB
    U["Analyst"] --> A["Sign-in and information barrier group"]
    A --> P["Plan: which company, period, metric"]
    P --> D["Financial data query"]
    P --> R["Search filings and transcripts"]
    D --> C["Calculator in code"]
    C --> W["Model writes the answer"]
    R --> W
    W --> V{"Check: every number matches a source"}
    V -- pass --> O["Answer with links to the page"]
    V -- fail --> F["Fix once, or show the facts without a summary"]
    O --> L["Record for compliance"]
    F --> L
```

**One request:** "How did Acme's operating margin change last year, and why?"

1. The plan step resolves "Acme" to one company ID and "last year" to its fiscal year 2025. Both are shown to the analyst.
2. The data query returns revenue and operating income for both years.
3. Code calculates:

   | | 2024 | 2025 |
   |---|---|---|
   | Revenue | $4,000M | $4,200M |
   | Operating income | $560M | $630M |
   | Operating margin | 14.0% | 15.0% |

4. Search finds what management said about the change.
5. The model writes: "Operating margin rose 1.0 percentage point, from 14.0% to 15.0%. Management attributed this to lower freight costs [10-K, p. 41]."
6. Code checks that each number in the text matches a retrieved or calculated value.

Note "percentage point". Saying margin "rose 1%" would be wrong, because it rose by about 7% in relative terms.

## 6. Component deep dives

### Why numbers go wrong

| Cause | Example | Design response |
|---|---|---|
| Wrong period | Fiscal year ends in June, not December | Store fiscal and calendar dates, and show the period |
| Wrong units | Thousands read as millions | Store the unit with the value |
| Restated figures | The 2024 number changed in the 2025 filing | Keep both, with filing dates. State which one is used |
| Different definitions | "Adjusted" compared with standard operating income | Store them as different metrics. Never mix them silently |
| Wrong company | Two companies with similar names | Use an ID, and ask if unclear |

### Facts as of a date

An analyst may ask, "What did we know in March?" Each value needs two dates: the **period** it describes and the **date it was published**. Without the second, a later correction can leak into a historical analysis.

### The number check

Code pulls every figure out of the draft and looks for a match, allowing for rounding and units. Anything unmatched blocks the answer.

This confirms the number is real. It does not confirm the **sentence** is right. "Revenue fell to $4,200M" would pass, although revenue rose. So a second check compares direction words with the calculated change, and a sample goes to human review.

### Fact, claim or inference

Label them differently in the answer:

- **Fact:** "Margin was 15.0%."
- **Company claim:** "Management attributed this to lower freight costs."
- **Inference:** "Freight fell as a share of revenue, which fits that explanation."

### How a figure is stored

| Field | Example |
|---|---|
| Company ID | ACME-001 |
| Metric and definition | Operating income, standard |
| Value, unit, currency | 630, millions, USD |
| Period | Fiscal year 2025, ended 30 June 2025 |
| Published | 14 August 2025 |
| Source | 10-K, page 41 |
| Replaces | None |

A restated figure is a **new row** that points to the old one. Nothing is overwritten, so any past answer can be reproduced.

### Loading a new filing

```mermaid
flowchart LR
    N["New filing"] --> S["Extract tagged figures"]
    N --> T["Split text by section"]
    S --> C{"Totals add up? Change looks plausible?"}
    C -- yes --> D["Financial data store"]
    C -- no --> H["Data analyst checks"]
    H --> D
    T --> I["Text index"]
```

Public companies in the US file key figures in a tagged format (XBRL). Use it where it exists, because it avoids reading numbers out of a page. Company-specific tags still need mapping to your standard metrics.

## 7. Security and privacy

- **Information barriers.** Deal teams may hold confidential information about a company. Their documents go in a separate index that other teams can't query. A filter on a shared index is weaker, because one bug exposes everything.
- **Questions are sensitive too.** "Analysis of Acme as a takeover target" reveals something. Protect chat logs like the documents.
- **Licensed data.** Check that the contract allows AI processing, and how much text may be shown.
- **Compliance is a partner from week one.** Ask them about record keeping, review of client material and required wording.

## 8. Evaluation

Build 300 questions with senior analysts. Cover easy lookups, multi-year comparisons, restated figures and questions with no answer.

| What | How it is measured | Launch bar |
|---|---|---|
| Numbers correct | Exact match in code, after rounding | 99% |
| Right company and period | Exact match in code | 99% |
| Explanation supported | Analyst review, then a checked model judge | 95% |
| Says "not disclosed" when true | Questions with no answer | 95% |
| Barrier breaches | Automated tests across teams | Zero |

A wrong number shown as fact is worse than no answer. Report "wrong" and "declined" separately, so the system isn't rewarded for guessing.

Be honest about sample size. With 300 questions and a 99% bar, three errors is a pass and four is a fail. Keep adding cases before making strong claims.

## 9. Cost and latency

| Item | Arithmetic | Result |
|---|---|---|
| Tokens per question | | 15,000 in, 800 out |
| Model cost (large model) | 15,000 × $3/M + 800 × $15/M | $0.057 |
| Per normal day | 6,000 × $0.057 | About $340 |
| Per peak day | 30,000 × $0.057 | About $1,700 |

These use the [placeholder prices](../README.md#about-the-numbers). Licensed data will probably cost more than the model.

**Latency target:** 10 to 15 seconds is fine here, because the manual route takes far longer. Show the figures first, and the explanation after.

## 10. What can go wrong

| Failure | What the user sees | Design response |
|---|---|---|
| New filing not loaded yet | Last quarter's figures | Show "data as of" on every answer |
| Table read incorrectly | A plausible wrong number | Prefer structured data. Check that totals add up |
| Transcript has an error | A misquote | Link to the source and the time in the call |
| Question assumes something false | An answer that accepts it | Correct it first: "Margin rose, it didn't fall" |
| Traffic spike in earnings season | Slow answers | Process new filings ahead of time, and queue long jobs |

## 11. Scaling and operations

**What limits scale**

| Limit | Response |
|---|---|
| Many filings on the same day | Load by priority: companies that analysts follow come first |
| Same question from many analysts | Cache by company, period, data version and barrier group |
| Long comparisons | Run as background jobs, and notify when ready |
| New metrics | A data owner approves each definition before use |

**What to monitor**

| Signal | Act when |
|---|---|
| Drafts blocked by the number check | Above the normal range. Often a data or prompt fault |
| Time from filing to available | Over 30 minutes |
| Figures held for manual checking | Queue older than 1 hour in earnings season |
| Errors reported by analysts | Every one becomes a test case |

## 12. Rollout and value

1. **Number lookup for one sector, ten analysts.** They compare every answer with their own work.
2. **Add explanations with quotes.**
3. **Add comparisons across companies.** Definitions differ between companies, so this is harder than it looks.

**Value:** time to prepare a company update, before and after. Also track how many errors reviewers find. Faster work with more errors is a loss.

## 13. Trade-offs

| Choice | What we gave up | When to revisit |
|---|---|---|
| Structured data for numbers | Figures that appear only in text | Add checked extraction for the most requested ones |
| Block unmatched numbers | Some correct answers | If reviewers say it blocks too much |
| Separate index per barrier | Simpler operations | Only if compliance agrees to another control |

## 14. The two-minute answer

> "The key point is that a wrong number is worse than no answer. So I'd split each question in two.
>
> For 'how much', we query structured financial data and do the math in code. The model never calculates and never uses a number from memory. For 'why', we search filings and transcripts, and quote the source. The model then writes it up.
>
> Before the analyst sees it, code checks that every number in the text matches a source. If one doesn't, we show the facts without the summary.
>
> Most errors here are about meaning: the wrong fiscal year, a restated figure, or adjusted compared with standard income. So every value carries its unit, its period and the date it was published.
>
> Deal teams get a separate index. I'd bring in compliance in week one.
>
> I'd test with 300 questions from senior analysts, and count wrong answers and declined answers separately. I'd start with lookups in one sector. The trade-off is that it will sometimes decline a question it could have answered, and for this customer that's right."

## 15. Follow-up questions

<details>
<summary><b>Models are good at math now. Why use code?</b></summary>

Code gives the same result every time and leaves a record of the formula. An auditor can check it. The cost is tiny, so there's no reason to accept even a small error rate.
</details>

<details>
<summary><b>An analyst says the answer is wrong, but it matches the filing. What now?</b></summary>

Check the definition first. They may use an adjusted figure, or a restated one. If so, the answer was unclear about which version it used. I'd fix the label and add the case to the test set.
</details>

<details>
<summary><b>Would you fine-tune a model on financial documents?</b></summary>

Not first. The main risks are stale and mismatched numbers, and fine-tuning fixes neither. I'd consider it later for a narrow job, such as classifying tables, if tests show a gap.
</details>

<details>
<summary><b>The head of research wants buy and sell recommendations. What do you say?</b></summary>

That changes the risk and the rules, so it's a decision for compliance and not a feature request. I'd offer something useful now: a summary of the evidence for and against, with sources, for the analyst to judge.
</details>

## 16. Common mistakes

- Letting the model calculate.
- Forgetting fiscal years and restated figures.
- Treating a citation as proof that the sentence is right.
- Mentioning compliance only at the end.
