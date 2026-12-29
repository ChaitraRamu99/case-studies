# Payables OS — an AI-powered accounts-payable platform

**I designed, built and operated an end-to-end invoice processing platform for a B2B steel trading marketplace — from the shared inbox to the ERP — replacing a paid external extraction tool. I'm an operations and process specialist, not a trained developer; I built it with AI-assisted development and owned every product and design decision.**

> Built during my time at a B2B steel trading marketplace. This case study describes my product, design and operational work. It contains no source code, prompts, data structures or company data.

---

## Process: before → after

| | Before | After |
|---|---|---|
| **Steps** | Open each PDF, re-type header and line items, find the purchase order, enter everything into the ERP | Invoice arrives, AI extracts it, a reviewer checks only flagged values and approves, the ERP receives clean data |
| **Tools** | Mailbox, a paid extraction tool, spreadsheets and the ERP, linked by hand | One platform from inbox to ERP |
| **Control** | No proof that every invoice in the mailbox was processed | Daily reconciliation reports any gap the next morning |
| **Errors** | Missed invoices found when suppliers chased payment; wrong-vendor payments fixed manually in the ERP | Flags with reasons, duplicate detection, and a hard block on paying the wrong company |
| **Quality** | Not measured | Measured per field and per supplier, based on real reviewer corrections |
| **Dependency** | Know-how in a few people's heads | Rules, history and audit trail in the system |

---

## At a glance

| | |
|---|---|
| **What** | An in-house platform that receives supplier invoices by email, classifies and extracts them with AI, lets a reviewer validate every value, checks them against business data and delivers approved invoices to the ERP |
| **Users** | A small finance and operations team (daily reviewers), the ERP owner, and management (reporting) |
| **My role** | Sole product owner, designer and builder — problem framing, requirements, build, testing, rollout, monitoring and iteration |
| **Replaced** | A paid external document-extraction tool plus manual re-typing |
| **Principle** | *AI extracts. A human validates. The system executes.* |

---

## The problem

Supplier invoices for steel trading are messy. They arrive in a shared mailbox in many formats, languages and layouts: material invoices, freight and logistics bills, credit notes, pro formas, reminders and duplicates — sometimes several documents in one email, sometimes forwarded by colleagues, sometimes as scans.

Processing them meant opening each PDF, re-typing the header and every line item, interpreting steel-specific line descriptions (grade, coating, dimensions, weights in mixed units), finding the right purchase order and entering everything into the ERP. The external extraction tool in use helped with simple documents but failed on exactly the cases that mattered:

- **Steel-specific line items.** A description such as a combined grade-and-coating designation with dimensions and weight in one string was extracted as free text, so the real work stayed manual.
- **Unusual documents.** Credit notes that look like invoices, forwarded emails where the sender is not the issuer, and invoices raised against another vendor's purchase order.
- **Silent failures.** If a document was missed at intake, nobody noticed until the supplier chased an overdue payment.
- **No trustworthy measure of quality.** There was no reliable answer to "how accurate is the extraction?" or "was every invoice that reached us actually processed?"

The goal was not just faster data entry. It was **confidence**: every invoice accounted for, every value traceable, nothing paid to the wrong company.

---

## My role

I owned the platform end to end:

- **Discovery** — shadowed the manual process, collected failure cases and turned them into requirements with the finance team and the ERP owner.
- **Product design** — workflows, review screens, validation rules, flag design and the integration contract with the ERP side.
- **Build** — a disciplined loop with an AI coding agent: one scoped instruction at a time, my review of every change, tests with every feature, development before production.
- **Rollout and operations** — migration from the old tool, monitoring, alerts, bug investigation and continuous improvement based on real usage.

Every line of code was AI-generated; every decision about *what* the system should do, every review and every release was mine.

---

## Product principles

1. **Nothing reaches the ERP without human approval.** Automation prepares; a person decides.
2. **Every AI value explains itself.** Each extracted field carries a confidence level, a short reasoning and its exact location on the document, so the reviewer can verify it in seconds.
3. **Flag loudly, never fail silently.** Every skipped, blocked or duplicate document states *why*, in plain language.
4. **Fail open on checks.** If a lookup service is unavailable, review continues with a visible warning — a safety net must never become an outage.
5. **Suggest, don't overwrite.** For ambiguous data (a missing tax ID, the likely purchase order, an inferred due date) the system proposes and the reviewer accepts with one click.
6. **Preserve the original.** Normalised values never replace what the supplier wrote; both are kept for traceability.

---

## How it works

```mermaid
flowchart LR
    A[Shared inbox] --> B[Intake & document detection]
    B --> C[AI classification]
    C --> D[AI extraction<br/>header + line items]
    D --> E[Review workspace<br/>confidence, sources, suggestions]
    E --> F[Validation gates]
    F --> G[Approval]
    G --> H[ERP delivery]
    G --> I[Reporting & analytics]
    J[Daily reconciliation] -.audits.-> A
    J -.alerts.-> E
```

### 1. Intake and document detection
A mail poller reads the shared inbox continuously. It detects invoice documents even in structurally unusual emails (multiple attachments, forwarded chains, inline documents) and identifies the **issuer from the document itself rather than from the email sender**, because many invoices are forwarded internally.

### 2. Classification
AI sorts each document into business types — material invoice, logistics invoice, credit note, other — or routes it to manual review when it is unsure. Non-invoices are logged with a reason instead of silently discarded.

### 3. Extraction
AI reads the document visually and extracts header data and line items. Steel-specific logic turns raw descriptions into structured values:

- **Grade and coating separated** automatically from combined designations.
- **Dimensions normalised** to millimetres and **weights to metric tonnes**, accepting the many units suppliers use, while keeping the original value.
- **Price per tonne** calculated when it is not printed.
- **Customs tariff codes** captured and flagged when confidence is low.

### 4. Review workspace
The reviewer sees the PDF next to the extracted data. Hovering a field highlights exactly where it came from on the page; a box-select tool lets the reviewer correct a value by marking the right area. Fields are coloured by confidence, and only genuinely open items demand attention.

### 5. Validation gates
Before approval, the invoice is checked against business data:

- **Tax ID validation** against the official EU service, with the confirmation stored for audit.
- **Due-date intelligence**: payment terms are parsed from many written forms (net days, end-of-month variants, immediate payment). When terms are missing, the system infers them from the supplier's history and explains its reasoning; if it cannot, it falls back to a safe default with a review warning.
- **Purchase-order matching**, including detection of invoices raised against another vendor's order.
- **Duplicate detection** by business identity, not just by file.

### 6. Approval and ERP delivery
Approved invoices are delivered to the ERP through a documented, versioned integration. Rejected or held invoices keep their full history.

### 7. Collaboration
Invoices can be assigned, sent for clarification, approval or escalation, discussed with @mentions, and every action is recorded in an activity history. Slack notifications link directly to the right invoice.

### 8. Reconciliation and monitoring
An independent daily job re-reads the mailbox with its own detection logic and compares it with what the platform processed. Any gap is reported the next morning with a diagnosed reason.

### 9. Analytics and quality
Built-in dashboards show volumes, turnaround and — most importantly — **extraction quality per field and per supplier**, based on what reviewers actually had to correct.

---

## Key decisions and trade-offs

1. **Build instead of buy (again).** Configuring the external tool further would have been cheaper in the short term, but it could not understand steel line items or our document edge cases. Owning the platform meant the domain logic lived where it was needed.
2. **Flag, don't block — except when provable.** Most mismatches produce a warning the reviewer must acknowledge. Only the demonstrable "pay the wrong company" case hard-blocks approval. A blocker built on unreliable signals gets ignored within a week.
3. **An independent audit instead of trusting the importer.** The reconciliation job deliberately does *not* reuse the intake logic. It turned a failure class that once surfaced after months into a next-morning alert, and found unknown cases on its first run.
4. **Duplicates by business identity, not bytes.** Suppliers re-send regenerated PDFs that defeat file-based deduplication; matching on invoice identity catches what byte comparison cannot.
5. **Explainability over raw accuracy.** A slightly less "clever" extraction that shows its source and reasoning is faster to review and easier to trust than an opaque one that is occasionally better.
6. **Evidence before fixes.** For every bug I first built a read-only probe, proved the root cause on real data, then changed behaviour — and kept the probe as a regression test.
7. **Additive integration contracts.** Every change to the data sent to the ERP was backwards-compatible and documented, so the receiving side never broke during rollout.

---

## Challenges and how I solved them

- **Defining "accurate".** Early numbers were misleading because every edit counted as an error. I split corrections into genuine extraction errors, expected fill-ins (data the supplier never provided) and formatting changes. Only then did the quality metric mean something — and point to where to tune next.
- **Forwarded and multi-document emails.** Sender-based logic misattributed invoices forwarded by colleagues. Moving to issuer-based detection from the document itself fixed a whole class of errors.
- **Building safely as a non-developer.** I set strict rules for working with the AI agent: one change at a time, tests with every feature, no two changes touching the same area, and my review before anything reached production.

---

## Impact

- **Replaced a paid external extraction tool** with a platform the team preferred to use.
- **Invoice handling went from days of manual work to minutes of review.**
- **Silent intake failures** went from "discovered months later" to a **Slack alert the next morning**.
- **Post-approval corrections fell to near zero**, tracked against a strict quality target with per-field analytics.
- **Prevented a class of wrong-vendor payment errors** that previously had to be fixed manually in the ERP.
- Gave finance and management, for the first time, a reliable view of invoice volumes, turnaround and data quality.

---

## What I learned

- **A non-developer can ship and run production software with AI** — if the process is disciplined: small reviewed changes, tests with every feature, development before production, evidence before conclusions.
- **Metric definitions matter more than dashboards.** A number you can't trust is worse than no number.
- **The best features came from investigating real failures**, not from a roadmap.
- **Trust is a feature.** Showing sources, reasons and history made reviewers faster than any amount of extra automation.
- **Domain knowledge is leverage.** Understanding steel grades, coatings and trading workflows was what made the extraction genuinely useful.

---

## Tech stack

JavaScript / Node.js, Express, React, Vite, SQLite, Claude API (vision-based classification and extraction), IMAP / Gmail, Slack API, EU VAT validation service, Airtable (legacy data), ERP API integration, Railway, Netlify. Built with Claude Code as an AI pair programmer.

---

## What I'd build next

- **A learning loop** that feeds per-field correction data back into supplier-specific extraction tuning.
- **Service and processing-cost invoices** billed against another vendor's material.
- **Assisted triage** where AI proposes approve or reject for low-risk documents, with the human still deciding.
- **Error-rate tracking over time** as a standing quality report for finance.
