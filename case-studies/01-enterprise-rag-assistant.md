# Case 1: Enterprise knowledge assistant

> **The question.** "We have 20,000 employees and documents spread across a wiki, shared drives and a policy portal. People can't find anything. We want an AI assistant that answers their questions. How would you build it?"

**Domain:** RAG · **The hard part:** showing each person only what they are allowed to see

## Headline

> "I'd build a RAG assistant that answers only from documents this employee can already open, and shows its sources. The permission filter runs inside the search, so restricted text never reaches the model. I'd launch with IT and HR questions, because they are common and easy to check."

Say this first, then ask your discovery questions.

## 1. Discovery

| Ask | Assumed answer | What it changes |
|---|---|---|
| Which questions do people ask most? | HR policy, IT how-to, product facts | Where to start, and the test set |
| Do documents have access rules? | Yes, by group, and they change daily | Permission filter is a core part |
| How current must answers be? | Policy changes within an hour | Update pipeline, not a weekly rebuild |
| What if the answer is wrong? | Annoying for IT, serious for HR | Sources required; HR can refuse and refer |
| Are there scans or tables? | About 10% are scanned PDFs | Text extraction step |

## 2. Scope and size

**In scope:** answering questions with sources. **Out of scope:** taking actions, and personal data such as "my leave balance" ([Case 2](02-live-tools-assistant.md) covers that).

| Item | Arithmetic | Result |
|---|---|---|
| Text to index | 2M documents × 3,000 tokens | 6B tokens |
| Chunks | 6B ÷ 500 tokens | 12M chunks |
| Vector storage | 12M × 1,024 numbers × 4 bytes | About 49 GB before index overhead |
| Questions per day | 20,000 people × 40% active × 5 | 40,000 |
| Average load | 40,000 ÷ 8 hours | About 1.4 per second |
| Peak load (assume 5×) | 1.4 × 5 | About 7 per second |

The query load is small. The hard parts are permissions, freshness and document quality.

## 3. Requirements

**Functional**

- Answer questions in chat, with a link to each source
- Handle follow-up questions
- Apply the same access rules as the source systems
- Say when no answer was found, and point to a contact
- Let users flag a wrong or outdated source

**Non-functional**

| Area | Target |
|---|---|
| Load | 40,000 questions a day, 7 per second at peak |
| Speed | First words within 2 seconds for 95% of questions |
| Freshness | Edits within 1 hour. Removed access within 5 minutes |
| Access | No restricted text, titles or links shown |
| Availability | 99.9% in working hours. Falls back to plain search |

## 4. Approach

**Choice:** RAG. The system finds relevant passages, then the model answers using only those passages.

| Rejected | Why |
|---|---|
| Fine-tune on the documents | Facts change, answers have no source, and it can't apply per-person access |
| Put everything in the prompt | 6B tokens won't fit |
| Agent that searches repeatedly | Slower and costs more. Add it later if multi-step questions fail the tests |

## 5. High-level architecture

```mermaid
flowchart TB
    subgraph Ingest["Keeping the index current"]
        S["Wiki, drives, portal"] --> E["Extract text and tables"]
        E --> C["Split into chunks"]
        C --> X["Index: text, vectors, access groups, date"]
    end
    subgraph Answer["Answering a question"]
        U["Employee"] --> A["Sign-in and groups"]
        A --> Q["Rewrite question if needed"]
        Q --> R["Search with permission filter"]
        X --> R
        R --> K["Rerank, keep the best 8"]
        K --> M["Model answers with sources"]
        M --> V["Check sources"]
        V --> U
    end
```

**One request:** an employee asks, "How much parental leave do I get in Germany?"

1. Sign-in gives us the person's identity and groups.
2. Search runs keyword and vector lookup **with the group filter applied**. It returns 50 candidates.
3. A reranker, a model that scores how well each passage fits the question, keeps the best 8.
4. The model answers from those passages and cites each one.
5. Code checks that every cited passage was really retrieved.
6. If nothing relevant was found, the assistant says so and links to the HR contact.

## 6. Component deep dives

### Permissions

Store the allowed groups with each chunk, and filter **during** the search.

Filtering afterwards causes two problems. Restricted text has already entered the system, and a user with limited access may get an empty page because all the top results were removed.

| Problem | Fix |
|---|---|
| Someone loses access at 10:00, but the index still has old groups | Sync permission changes separately and fast. For sensitive sources, check the source system again before answering |
| A cached answer is shown to someone without access | Include the user's access groups in the cache key, or don't cache sensitive sources |
| The source permissions are wrong | The assistant will expose it. Run an oversharing report before launch |

That last row matters most. Search makes old permission mistakes easy to find.

### Retrieval quality

- **Chunk by structure.** Split on headings, and keep tables whole. Add the document title and section to each chunk.
- **Use both searches.** Vectors find meaning. Keywords find exact codes such as "Form HR-27".
- **Use dates and status.** Prefer the current version, and drop archived ones.
- **Fix the source.** If two live policies disagree, show both and alert the owner. Better retrieval can't settle it.

### Time budget

| Step | Budget |
|---|---|
| Sign-in and group lookup (cached for 5 minutes) | 50 ms |
| Rewrite a follow-up question, small model | 300 ms |
| Keyword and vector search, in parallel | 200 ms |
| Rerank 50 candidates | 150 ms |
| Model produces its first words | 1,000 ms |
| **Total** | **1,700 ms** |

That leaves 300 ms spare. If it runs over, skip the rewrite for first questions, which don't need it.

### Data stored with each chunk

| Field | Used for |
|---|---|
| Document ID, section, link | Sources, and replacing a document's chunks together |
| Allowed groups | Permission filter |
| Updated date, status | Preferring current versions |
| Embedding model version | Safe upgrades |

### Keeping the index current

- Source systems send change events. These are fast but sometimes get lost.
- A nightly comparison with each source catches what was missed.
- Access removals and deletions have their own queue, so a large import can't delay them.
- Changing the embedding model means re-indexing everything. Build the new index beside the old one, test it, then switch.

## 7. Security and privacy

- Documents can contain hidden instructions. This assistant has no tools and can't send anything out, so the damage is limited to a bad answer.
- Don't render links or images that the model invents. They can leak data through the address.
- Keep chat logs for a fixed period, and limit who can read them. Questions about leave or health are sensitive.
- Agree with legal which sources stay out of the index.

## 8. Evaluation

Build 200 questions with HR and IT experts. Include 40 that have **no** answer in the documents.

| What | How it is measured | Launch bar |
|---|---|---|
| Right passage found | Correct passage is in the top 8 | 90% |
| Answer correct | Expert grades, then a checked model judge | 90% |
| Supported by the source | Each claim appears in the cited passage | 95% |
| Declines when it should | Of the 40 unanswerable questions | 90% |
| Access control | Automated tests with users from different groups | Zero failures |

The first row tells you what to fix. If the right passage wasn't found, changing the prompt won't help.

## 9. Cost and latency

| Item | Arithmetic | Result |
|---|---|---|
| Input per question | 8 chunks × 500 + 1,000 for instructions | 5,000 tokens |
| Output per question | | 400 tokens |
| Model cost | 5,000 × $1/M + 400 × $5/M | $0.007 |
| Per month | 40,000 × 22 days × $0.007 | About $6,200 |

These use the [placeholder prices](../README.md#about-the-numbers). Search, reranking and staff are extra.

**Latency target:** first words within 2 seconds. Stream the answer. The easiest saving is to send fewer, better passages.

## 10. What can go wrong

| Failure | What the user sees | Design response |
|---|---|---|
| Old policy retrieved | A confident, outdated answer | Show the document date, and remove archived versions |
| Nothing relevant found | An invented answer | Decline and refer to a person |
| Permission sync fails | Possible exposure | Alert, and stop serving that source |
| Model provider is down | No answer | Show the search results without a summary |

## 11. Scaling and operations

**What limits scale**

| Limit | Response |
|---|---|
| Source system API limits | Separate queue and rate limit for each source |
| Search memory | Compress vectors. One byte per number cuts 49 GB to about 12 GB, then re-test retrieval |
| Filtered search on narrow groups | Load-test with users who can see very few documents |
| Model rate limits | Reserve capacity for the 9 a.m. peak |

**What to monitor**

| Signal | Act when |
|---|---|
| Delay in applying access changes | Over 5 minutes |
| Share of questions declined | Sudden change in either direction |
| Right passage found, on the weekly test | Below 90% |
| Documents flagged as outdated | Send to the document owner |

## 12. Rollout and value

1. **Weeks 1–3:** IT how-to only, one department, 100 questions tested.
2. **Weeks 4–8:** add HR policy, after the oversharing report.
3. **After that:** one source at a time, each with its own test questions and an owner.

**Value:** measure how often people find an answer without opening a ticket. Compare ticket volume for covered topics before and after. Don't count "questions asked" as success.

## 13. Trade-offs

| Choice | What we gave up | When to revisit |
|---|---|---|
| Single search per question | Multi-step questions | If they are a large share of failures |
| Filter during search | Some search speed | If filtered search misses its time target |
| Decline when unsure | Some answers it could have given | If experts say it declines too often |

## 14. The two-minute answer

> "I'd start with one thing: IT and HR questions, answered with sources. The query load is small, about seven a second at peak. The hard part is access.
>
> When someone asks a question, we know their groups from sign-in. We search by keyword and meaning, and the permission filter is part of the search, so restricted text never reaches the model. We keep the best eight passages. The model answers only from those and cites them. If we find nothing good, it says so.
>
> I'd test with 200 real questions, including some with no answer. I'd measure retrieval separately from the answer, so we know what to fix. Access tests must have zero failures.
>
> Before launch I'd run an oversharing report, because search makes old permission mistakes visible. Then I'd launch with one department and add sources one at a time. What I'm giving up is multi-step questions. I'd add those if the tests show people need them."

## 15. Follow-up questions

<details>
<summary><b>The model can read very long inputs now. Why not skip retrieval?</b></summary>

For a small, fixed set of documents, that can be the right choice. Here there are 2M documents, each person sees a different subset, and you pay for every token you send. Retrieval also gives you a source to check.
</details>

<details>
<summary><b>Answers are wrong 20% of the time. What do you do?</b></summary>

Take the wrong answers and sort them by cause: document missing, passage not retrieved, passage retrieved but ignored, or source itself wrong. Fix the largest group first. Each cause has a different fix.
</details>

<details>
<summary><b>How do you handle a question like "compare our travel policy in France and Japan"?</b></summary>

One search may return only one country. Split it into two searches and combine the results. I'd add this step only for questions that need it, because it adds time and cost.
</details>

<details>
<summary><b>The CEO wants salary files included. What do you say?</b></summary>

I'd ask what question they want answered. Salary data has narrow access and belongs in a system with its own controls. I'd keep it out of the index and, if needed, offer a separate report with its own access review.
</details>

## 16. Common mistakes

- Adding permissions at the end, or trusting the prompt to enforce them.
- Measuring only the final answer.
- Forgetting caches when talking about access.
- Choosing a vector database before asking about the documents.
