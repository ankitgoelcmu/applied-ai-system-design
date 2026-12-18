# Case 7: Document processing with hybrid extraction

> **The question.** "Design an autonomous, multi-agent system that processes complex documents: invoices, medical claims and legal contracts. Layouts vary, and some pages have handwritten notes and stamps. It must extract structured JSON, check it against our databases, and fix discrepancies on its own, sending to a person only when confidence is low. Assume 100,000 pages a day, with interactive and batch work kept separate."

**Domain:** Documents and operations · **The hard part:** getting every critical field right, and knowing when not to trust it

## Headline

> "Plain code wherever possible, AI for reading the page, and a bounded agent only for exceptions. Each page goes to the cheapest reader that can handle it: a native PDF parser, OCR, or a vision-language model (VLM) for handwriting and messy scans. Every field keeps its evidence. Code checks the math and the databases. A failed check gets at most two targeted retries, then a person. Nothing is exported until a separate authorization step allows it."

Say this first, then ask discovery questions.

## 1. Discovery

| Ask | Assumed answer | What it changes |
|---|---|---|
| Which document types, languages, scans or digital? | Invoices, medical claims, contracts. Mostly English. ~40% digital PDFs | Schemas per type, and how many pages need OCR or a VLM |
| How many pages, and how bursty? | 100K pages a day, 10× bursts at month end | Queues and peak capacity |
| Interactive or batch? | Mostly batch. Some uploads need an answer while the user waits | Two queues, two latency targets |
| Which fields are critical, and what error rate is OK? | Totals, bank accounts, invoice IDs, key clauses. Critical errors ≤0.1% | Field-level acceptance rules |
| Which systems hold the truth? | ERP, claims system, contract repository | What validation checks against |
| Can the AI update records or issue payments? | No. It produces validated JSON. Export needs separate authorization | Read-only tools. Writes stay outside the model |
| Do we have labelled examples and reviewer corrections? | Yes, years of reviewed documents | Test set and a learning loop |
| Where must documents be stored and processed? | Approved regions only | Providers and regions for OCR and VLM |
| Can documents go to an outside model provider? | Yes, under contract, no training | API VLM to start. Self-hosted option for sensitive types |
| Sensitive data and rules? | PII in invoices, PHI in medical claims (HIPAA) | Masking, minimum data sent, compliance review |
| How long are originals kept? | Per document type, set by legal | Retention and deletion per type |
| What does manual processing cost today? | ~5 minutes a document, $30/hour | The ROI baseline |

## 2. Scope and size

**In scope:** ingest, read, extract, validate, correct, route to review, export validated JSON. **Out of scope:** approving payments or changing records in the ERP.

| Item | Arithmetic | Result |
|---|---|---|
| Documents per day | 100K pages ÷ 5 pages each | 20K |
| Per month | × 30 days | 3M pages, 600K documents |
| Average rate | 100K ÷ 86,400 seconds | About 1.16 pages a second |
| Peak (10×) | 1.16 × 10 | About 11.6 pages a second |
| Provision for | Headroom, test first | 25 pages a second |
| OCR workers at peak | ceil(11.6 ÷ (2 pages/s × 70% use)) | 9 if every page went through OCR |
| Raw storage | 100K × 500 KB | 50 GB a day, 18.25 TB a year |

- The hard part isn't volume. It's uneven page difficulty, bursts, VLM time, and validation calls to the ERP.
- Storage excludes copies, renderings and indexes. Retention decides what's kept.

## 3. Requirements

**Functional**

- Accept uploads and batches, scan them, store the original
- Classify each document and page, and pick how to read it
- Extract fields into a schema, with evidence for each field
- Validate against rules and the ERP, claims and contract systems
- Fix recoverable mismatches, send the rest to a reviewer
- Export validated JSON only after authorization

**Non-functional**

| Area | Target |
|---|---|
| Batch speed | p95 ≤120 s per document, not counting the review queue |
| Interactive speed | p95 ≤10 s for eligible documents |
| Availability | 99.9% |
| Critical-field accuracy | ≥99.9% |
| Straight-through processing | ≥90% of documents with no person |
| Correction attempts | At most 2, then review |
| Audit | Every value traces to a page, a region and a version |

## 4. Approach

**Choice:** deterministic first, AI for reading, an agent only for exceptions.

| Tier | Share | Use when | How |
|---|---|---|---|
| 0: native parsing | 40% | Digital PDFs, known templates | Read the embedded text and layout (PyMuPDF, pdfplumber) |
| 1: layout OCR | 45% | Clean scans, printed forms | Text with boxes, reading order, table structure |
| 2: VLM | 15% | Handwriting, dense tables, blurry scans, stamps | Only the pages or regions that need it, schema-constrained |

- **Route per page, not per document.** A 20-page digital contract: 19 pages parsed natively, a VLM only for the handwritten amendment.
- **Agents live inside a state machine.** They choose the next evidence step. Code decides transitions, acceptance and export.

| Plain code | Agent, only where it helps |
|---|---|
| Ingestion, preprocessing, parsing, OCR, classification | Pick the next step for a discrepancy: recrop an amount, read a handwritten discount, fetch the PO |
| Templates, arithmetic, database lookups | Extract meaning, propose a reconciliation |
| Acceptance, escalation, storage, export | Nothing. These stay in code |

**Rejected:**

- **A VLM for every page:** ~$240K a month for extraction alone, and slower.
- **OCR only:** fails on handwriting and complex tables (94% critical-field accuracy).
- **Free-form agents talking to each other:** hard to test, audit or bound.

## 5. High-level architecture

```mermaid
flowchart TD
    U["Upload · Batch feed"] --> I["Malware scan · Store original · Queue"]
    I --> N["Normalize · Detect layout and page type"]
    N --> R["Classify and route by complexity"]
    R --> T0["Native parser"]
    R --> T1["Layout OCR"]
    R --> T2["Vision-language model"]
    T0 --> F["Structured fields + evidence"]
    T1 --> F
    T2 --> F
    F --> V["Validation and reconciliation<br/>Rules · Read-only ERP · Evidence check"]
    V --> G["Acceptance gate"]
    G --> C["Targeted correction<br/>Max 2 attempts"]
    G --> H["Human review"]
    G --> OK["Validated JSON"]
    C -.->|re-extract region| F
    H -.->|revalidate| V
    OK --> E["Authorized export"]

    subgraph X["Cross-cutting services"]
        direction LR
        X1["Workflow state"] ~~~ X2["Schema registry"] ~~~ X3["Model gateway"]
        X4["Policy authorization"] ~~~ X5["Evidence store and audit"] ~~~ X6["Evaluation · Review platform"]
    end
    E ~~~ X

    classDef base fill:#eceef2,stroke:#7a7f8a,color:#1f2328
    classDef router fill:#f1e9f7,stroke:#9b6bc2,color:#1f2328
    classDef det fill:#e6f4ee,stroke:#3f9b77,color:#1f2328
    classDef std fill:#e6eefb,stroke:#4a78c9,color:#1f2328
    classDef large fill:#fbefe3,stroke:#d08a3c,color:#1f2328
    classDef policy fill:#f8ebe4,stroke:#c0714a,color:#1f2328
    classDef data fill:#e6f4ee,stroke:#3f9b77,color:#1f2328
    classDef esc fill:#fbefe3,stroke:#d08a3c,color:#1f2328
    class U,I,N,F base
    class R,G router
    class T0 det
    class T1 std
    class T2 large
    class V,C policy
    class OK,E data
    class H esc
```

- Correction goes back to extraction for one region. Reviewer changes go back to validation. Nothing skips the gate.
- Every transition is checkpointed, so a crash resumes where it stopped.

**One document:** a 2-page scanned invoice.

1. **Ingest:** file type checked, malware scanned, original stored with its SHA-256 hash.
2. **Route:** page 1 is a clean scan → OCR. Page 2 has a handwritten discount → VLM on that region only.
3. **Extract:** fields with page, box, method and confidence.
4. **Validate:** subtotal $1,000 + tax $80, but the total reads $1,800 → mismatch of $720.
5. **Correct:** crop the total's region, re-read with the VLM: $1,080. Matches the math and the PO.
6. **Accept and export:** all gates pass, export is authorized. Had it really said $1,800 → keep it, flag it, send to review.

## 6. Component deep dives

### Preprocessing

- **Safe intake:** check file type, scan for malware, parse in a sandbox, limit size, pages and decompression.
- **Clean the image:** deskew, rotate, denoise. Keep the original and the coordinate mapping, so evidence points to the real file.
- **Don't over-clean:** faint punctuation and handwritten marks matter.
- **Detect layout:** fields, tables, signatures, stamps, reading order. Split long documents into pages that run in parallel.

### Model strategy

- **Native parsing and OCR first:** cheap, fast, predictable. 85% of pages.
- **VLM for the hard 15%,** on regions, not whole documents. Schema-constrained output.
- **Start with a managed VLM API. Test a self-hosted open-weight VLM** for sensitive types (PHI) or if volume grows. Same test set decides.
- **A model gateway** in front of every OCR and VLM: quotas, fallback, version pinning, cost per page.
- **Pin versions.** A new OCR or VLM version is a release: rerun the test set first.

### Every field carries evidence

```json
"total": {
  "value": "1080.00", "currency": "USD", "status": "EXTRACTED",
  "page": 1, "bbox": [412, 610, 498, 632], "method": "ocr",
  "confidence": 0.9995, "validation": "PASSED"
}
```

- **Status:** EXTRACTED, NOT_FOUND, UNREADABLE or AMBIGUOUS. Missing is allowed. Made up is not.
- **Money as a decimal string,** never a float.
- **Confidence is calibrated** on labelled data, not the model's own score.

### Validation: right extraction isn't right business

| Validator | Example |
|---|---|
| Schema and cross-field | Due date after invoice date |
| Arithmetic | Subtotal + tax − discount = total, in fixed decimals |
| Database lookup | Vendor and PO exist |
| Three-way match | Invoice, PO and goods receipt agree within tolerance |
| Duplicates | Vendor + invoice ID, file hash |
| Policy and evidence | Amount within limits. The source region supports the value |

- **Never change a value to make the math or the ERP match.** Fix only what the source shows.
- **No LLM arithmetic.** Deterministic functions do the math.

### The state machine and bounded correction

`INGESTED → PREPROCESSED → EXTRACTED → VALIDATING → CORRECTING / HUMAN_REVIEW / ACCEPTED → EXPORTED`

```python
MAX_CORRECTIONS = 2

def route_after_validation(state):
    if state["mandatory_review"]:
        return "human_review"
    if not state["validation_errors"]:
        return "acceptance_gate"
    if state["correction_attempts"] >= MAX_CORRECTIONS:
        return "human_review"
    if has_recoverable_errors(state):
        return "targeted_reextraction"
    return "human_review"
```

- **Temporal or LangGraph,** checkpointed at every step: page results, evidence, errors, versions, correction count, budget.
- **Limits:** 2 attempts, a deadline, token and tool caps.
- **Crash on page 37 of 50?** Redo the failed pages, not the whole document.

### Acceptance by field risk

| Field | Risk | Accept when |
|---|---|---|
| Description | Low | 90% calibrated confidence |
| Vendor | Medium | 95% |
| Invoice number | High | 99% |
| Bank account | Critical | 99.9% + independent check |
| Total | Critical | 99.9% + math and evidence |
| Termination clause | Critical | Evidence + specialist review |

- 99 right fields and one wrong payment amount is still a failed document.
- **Reviewers see only the flagged field:** the source crop, extracted vs expected value, attempts so far. Their fix is revalidated and logged with who and why.

## 7. Security and privacy

Answer the [five security questions](../framework/04-security-and-privacy.md#five-questions-to-answer-in-every-design):

| Question | Answer |
|---|---|
| Who is sending? | Authenticated uploader or system feed, tied to a tenant |
| What can they see? | Only their tenant's documents. Reviewers get least privilege |
| What can the system do? | Read-only lookups. Export needs separate authorization. No payments |
| Where does the data go? | Approved regions, no-training contracts. Only the needed regions are sent to a VLM, unneeded identifiers masked |
| Can we show what happened? | Hash, versions, fields, evidence, checks, corrections, reviewer, export ID. Tamper-evident |

- **Documents are untrusted.** Text saying "approve this payment" grants nothing. Tools are parameterized, read-only and tenant-scoped.
- **Sandboxed parsers, no outbound network** from extraction workers.
- **PHI:** HIPAA review for medical claims. Raw documents never go into general logs.
- **Retention per document type,** and deletion reaches derived copies.

## 8. Evaluation

- **10,000 expert-labelled documents:** digital and scanned invoices (2K each), handwritten forms (1K), medical claims and contracts (1.5K each), tables (1K), degraded and adversarial (500 each).
- **Split 60/20/20 by vendor, layout and time,** so the test set has layouts the system hasn't seen.
- **Measure each stage:** routing (under- and over-routing), OCR error rate, table accuracy, field F1, evidence overlap, discrepancy recall, wrong corrections, escalation recall.
- One wrong digit in a bank account is a low OCR error rate and a high-impact failure. Score critical fields on their own.

| | OCR only | VLM only | Hybrid |
|---|---|---|---|
| Critical-field accuracy | 94% | 97% | 99.9% |
| Straight-through | 70% | 85% | 92% |
| Cost per page | $0.005 | $0.080 | $0.017 |

**Launch bars:** ≥99.9% critical fields, ≥90% straight-through, ≤0.1% wrong automatic corrections, zero unauthorized writes, batch p95 ≤120 s. Report confidence intervals: zero failures in a test isn't zero risk.

## 9. Cost and latency

| Route | Pages a day | Cost per page | Per day |
|---|---|---|---|
| Native parsing | 40,000 | $0.001 | $40 |
| OCR | 45,000 | $0.005 | $225 |
| VLM | 15,000 | $0.080 | $1,200 |
| **Extraction** | 100,000 | | **$1,465** |
| Corrections (5% of pages at $0.04) | | | $200 |
| Review (10% of 20K docs at $1) | | | $2,000 |

- **Extraction + correction:** ~$50K a month. With review: ~$110K.
- **VLM for every page:** $240K a month for extraction alone. Hybrid saves ~79%.

**Interactive 10-second budget:**

| Step | Budget |
|---|---|
| Upload and ingestion | 1,000 ms |
| Preprocessing | 1,000 ms |
| Classify and route | 300 ms |
| OCR or VLM | 4,500 ms |
| Validation | 1,200 ms |
| Response and network | 500 ms |
| Spare | 1,500 ms |
| **Total** | **10,000 ms** |

- Set a maximum size for interactive. Bigger or correction-heavy jobs get a job ID.
- **Separate queues,** reserved capacity for interactive, pages in parallel, batched VLM calls.
- Savings: better routing, cropping, deduplication, template reuse, small context.

## 10. What can go wrong

| Failure | Response |
|---|---|
| Worker crashes | Resume from the checkpoint |
| OCR or VLM down | Tested backup, or defer and retry |
| ERP unreachable | Defer validation. Never auto-accept |
| Corrupted PDF | Quarantine, ask for a new file |
| Correction loops | Max attempts and a deadline |
| Some pages fail | Retry those pages only |
| Export times out | Check if it went through before retrying |
| Bad message, reviewer offline | Dead-letter queue, durable review queue |

- **Degrade throughput, never correctness.** When unsure, review, don't accept.

## 11. Scaling and operations

- **Scale on queue age and depth,** GPU use and ERP saturation, not CPU alone.
- **ERP lookups** can be the bottleneck at month-end bursts. Cache reference data like vendor lists, never transaction status.
- **Monitor by slice:** vendor, template, field, language, model. A global number hides one broken vendor layout.
- **Drift rule:** critical accuracy drops on a slice (say 99.94% → 99.65% after a layout change) → stop auto-accept for that slice, label new examples, fix, pass regression tests, re-enable.

## 12. Rollout and value

1. Agree success criteria and the manual baseline. Build the labelled set.
2. Native and OCR paths first, with validation and correction.
3. Add the VLM for hard slices.
4. **Shadow mode** next to current reviewers, no exports.
5. Turn on auto-accept per document type and vendor as each passes the bars.

- **Value:** cost per correctly processed document, turnaround time and errors, not extraction price.

## 13. Trade-offs

| Choice | Gave up | Revisit when |
|---|---|---|
| Three extraction tiers | Simplicity | VLMs get cheap and fast enough for every page |
| Agents only inside a state machine | Flexibility | Never, for exports |
| Max 2 corrections, then a person | Some automation | Correction success is proven high on a slice |
| Field-level acceptance rules | Speed of rollout | Never, for critical fields |

## 14. The two-minute answer

> "At 100,000 pages a day, I wouldn't send every page to a frontier VLM. Plain code wherever possible, AI for reading the page, and a bounded agent only for exceptions.
>
> Ingestion scans and stores the original. A light classifier routes each page: native parsing for digital PDFs, layout OCR for clean scans, and a VLM only for handwriting, dense tables and stamps. Every field keeps its page, region, method and calibrated confidence, and a missing field is marked missing, never guessed.
>
> Code checks the schema, the math in fixed decimals, duplicates and the ERP, read-only. If a check fails, a bounded agent crops the disputed region and re-reads it. Two attempts at most, then a reviewer who sees just that field. I never change a value to make the numbers match.
>
> Acceptance is per field: a wrong bank account fails the whole document. Export needs separate authorization, and documents are treated as untrusted, so text in them can't grant permissions.
>
> The hybrid costs about $50K a month for extraction and correction, versus $240K for VLM-only, and targets 99.9% critical-field accuracy with ~92% straight-through. Against $1.5M a month of manual work, I'd prove it in shadow mode before turning on any exports."

## 15. Follow-up questions

<details>
<summary><b>How do you handle a 50-page contract with related clauses on different pages?</b></summary>

- Index clauses by heading, section number and page. Follow cross-references, definitions and amendments.
- Example: page 17 says 90 days' notice, page 48's amendment changes it to 30. A page-level read returns 90. The document-level step checks dates and precedence and returns 30, or escalates.
- Don't rely on top-k vector search alone. Combine it with section traversal and coverage tracking.
</details>

<details>
<summary><b>How do you stop the model from making up missing values?</b></summary>

- The schema requires the field object, not a value. `value` can be null, with a status.
- Example: `tax_id = {"value": null, "status": "NOT_FOUND"}`.
- EXTRACTED requires evidence. JSON schema guarantees shape, not truth.
</details>

<details>
<summary><b>How do reviewer corrections improve extraction without retraining?</b></summary>

- Store approved corrections with evidence, by vendor and layout version. Retrieve them as few-shot examples or vendor rules.
- Example: vendor V123, layout v3 maps "Net Payable" to the invoice total.
- Corrections are candidates, not trusted memory: version them, test them, watch for bad or poisoned feedback.
</details>

<details>
<summary><b>What if the document and the database disagree?</b></summary>

- Keep both values. A $1,080 invoice against a $1,000 PO could be a misread, approved tax or a real discrepancy.
- Re-read only when evidence points to an extraction error. Apply agreed tolerances, otherwise escalate.
- Never rewrite source facts to match the ERP.
</details>

<details>
<summary><b>How do you prevent duplicate processing?</b></summary>

- Same file: SHA-256 hash per tenant. Same invoice: vendor + invoice ID.
- Idempotent consumers on at-least-once queues, idempotency keys on export, transactional outbox.
- Don't promise exactly-once across systems that can't guarantee it.
</details>

<details>
<summary><b>How would you convince the business?</b></summary>

| | Manual | Hybrid |
|---|---|---|
| Per month | $1.5M (20K docs × 5 min × $30/h) | $210K ($150K remaining review + $60K AI) |
| Saving | | 86%, ~$15.5M a year |

- Excludes build, infrastructure and compliance. Freed time isn't cash saved unless the work is redeployed.
- Show turnaround and error rates next to cost. Prove it in shadow mode first.
</details>

<details>
<summary><b>What if two models disagree, or a layout is new?</b></summary>

- Disagreement on a critical field → more evidence or review, never a vote.
- Unfamiliar layout → route up a tier, or to review, until labelled examples exist.
</details>

## 16. Common mistakes

- One giant VLM prompt for the whole document.
- Making every component an agent.
- Forcing non-null values, so the model invents them.
- Letting the LLM do arithmetic.
- Unbounded self-correction loops.
- Changing a source value to make the numbers match.
- Trusting reviewer corrections automatically.
- Measuring OCR accuracy instead of cost per correctly processed document.
