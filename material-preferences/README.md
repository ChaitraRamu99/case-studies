# Material Preferences — turning buyer emails into structured purchasing preferences

**Steel buyers tell a trading marketplace what they want to buy by email: free text, often incomplete, in half a dozen European languages, with one message frequently describing several distinct requirements. I owned the operational process that turned those emails into structured "purchasing preferences" the platform's matching engine could use. I first automated it with a no-code pipeline and an LLM, then designed and built a working prototype of a dedicated module inside the company's trading application: an AI-assisted inbox where the model extracts, a human validates by exception, and the system uploads. The project encoded years of steel-domain knowledge (product forms, EN grades, coatings, surface finishes) into rules the AI and the UI apply consistently.**

> Built during my time at a B2B steel trading marketplace. This case study describes my product, design and operational work. It contains no source code, prompts, data structures or company data.

## Process: before → after

| | Before | After |
|---|---|---|
| **Steps** | Read each email, interpret it, fill a spreadsheet template by hand, export, upload | Email arrives, AI extracts it into rows, a reviewer checks only flagged values, the system validates and uploads |
| **Tools** | Up to five tools (mailbox, automation, spreadsheet, chat, admin tool) | One screen inside the trading application (working prototype) |
| **Incomplete emails** | Follow-up by separate email, answers tracked by memory | Missing values flagged; clarification request sent and answered in the same thread |
| **Traceability** | None: no record of where a value came from or who changed it | Every value linked to its source sentence; every change in an audit trail |
| **Dependency** | Fully dependent on one person; nothing moved when I was away | Rules and vocabulary written down and applied consistently by anyone |
| **Errors** | Found only when a buyer received the wrong offer | Form-vs-dimension warnings and validation before upload |

## At a glance

| | |
|---|---|
| **What** | An AI-assisted workflow and application module that converts buyer preference emails into validated, structured purchasing preferences |
| **Users** | Operations (me, as the daily reviewer), sales and account managers (as senders of forwarded requests and consumers of the preferences), the platform's matching engine |
| **My role** | Process owner, product designer, domain-rule author, and builder (AI-assisted development) |
| **Status** | Phase 1 automation in daily use; Phase 2 module a working prototype with the core flow end to end; upload integration and lifecycle features designed and partly built |
| **Principle** | **AI extracts. Human validates. System executes.** |

## The problem

A buyer's "material preference" is the standing description of what they purchase: product form, grade, coating, surface finish, dimensions, quality tier, certificates, delivery region. The platform matches inventory against these preferences, so their quality directly drives which offers buyers receive.

Preferences arrived in a shared mailbox as free-text emails. A typical message might say, in German, "we are looking for galvanised material, grade X, thicknesses a to b, coating from Y to Z, delivery to our site" — and nothing about product form, width, or certificate. Others arrived as internal forwards from account managers, as replies in a long thread where the newest message silently overrode the older ones, or as a PDF scan with no text at all.

One email never equals one preference. A single request covering two product forms, a range of coating masses and three thickness groups legitimately expands into dozens of preference rows, because the downstream template stores one value per row for several attributes.

Before any tooling, I read each email, interpreted it with domain knowledge, filled a spreadsheet template by hand, and uploaded the file. It was slow, it depended entirely on me, and errors were invisible until a buyer received the wrong offer.

## My role

I owned this process end to end: the mailbox, the interpretation rules, the template, the upload, and the quality of what landed in the system. I am an operations and process specialist, not a software engineer; I build tools with AI-assisted development, which means I design the workflow, write the rules and the acceptance criteria, review every change, and run it myself. For this project I also wrote the extraction instructions the model works from, designed every screen, and ran the stakeholder reviews with my manager, sales leadership and the backend engineer who would later integrate the module.

## Product principles

1. **AI extracts. Human validates. System executes.** The model does the reading; a person confirms; only then does anything change in the platform.
2. **Never invent.** A value the buyer did not state stays empty and is flagged, never guessed.
3. **Nothing is mandatory.** Buyers omit things. The tool must accept an incomplete preference rather than block it.
4. **Exception-based review.** Show the reviewer only what the AI is unsure about; everything else should take seconds.
5. **The buyer's own words win.** When the buyer names the product form, no automatic rule may overrule it; rules may only warn.
6. **Append, never silently edit.** Preferences are only added, refreshed or explicitly retired by a human action; the system never deletes or rewrites one on its own.
7. **Universal rules, not per-email fixes.** Every correction to the extraction must be expressed as a rule that applies to all future emails.

## Phase 1: the first automation

I built the first version with no-code tooling and an LLM API, without a developer:

1. A mailbox watcher detects a new email in the preferences inbox.
2. The email body, including quoted thread content, is sent to the model with a detailed instruction set I wrote: how to distinguish the buyer's request from our own offers in the same thread, how newer replies override older ones, how to normalise grades and dimensions, and how to split a request into rows according to the template's single-choice columns.
3. The model returns structured rows, which are written to a spreadsheet.
4. I receive a chat notification, open the sheet, compare it against the original email, correct what is necessary, export the file and upload it into the platform's admin tool.

This removed most of the typing and made the interpretation consistent. In practice I corrected only a small share of the output. But the workflow still ran across five tools, every email still passed through my hands, nothing was traceable afterwards, and when I was away, nothing moved. My manager flagged that single point of failure explicitly.

## Phase 2: the module inside the trading application

The target: **email → AI extraction → review → validate & upload**, in one screen of the trading app, with no spreadsheet and no file handling.

I started with a high-fidelity click-through prototype that matched the application's existing design system, reviewed it with the team, incorporated my manager's change requests as acceptance criteria, and then built the working version. What exists today:

**Inbox.** A work queue of everything that arrived in the preferences mailbox, with status (new, processing, ready for review, needs attention, uploaded, failed), extracted grades, row count, age, and assignee, plus a metric strip and filters. Senders whose company is unknown to the platform are tagged; internal forwards from colleagues are distinguished from direct buyer emails.

**Automatic extraction.** The mailbox is polled directly; each new email goes through the same extraction logic as Phase 1, now with an added vocabulary layer (allowed values per attribute, surface codes, trade abbreviations in German and English) so the output lands in the template's terms without manual mapping.

**Review workspace.** A split screen: the original email on the left, the extracted preference rows on the right as an editable grid grouped by product form. Clicking any extracted value highlights the phrase in the email it came from. Cells carry one of three states: *review suggested*, *not stated by the buyer*, or *inferred*. Rows can be edited inline, added, duplicated, deleted or bulk-marked as reviewed; an edit can be applied to all sibling rows in one click; every change is written to an audit trail. The AI summary at the top states what the buyer wants and how many fields need attention.

**Incomplete and ambiguous emails.** Missing dimensions are flagged, not blocked. When the buyer's stated form disagrees with the dimensions given, the row shows a warning and keeps the buyer's word. A "request clarification" action drafts a reply from the preferences mailbox to the buyer or the forwarding colleague, pre-filled with the open questions; the answer comes back into the same thread and is shown next to the original.

**Non-English emails.** A translate-to-English toggle for the reviewer; extraction always runs on the original text, so translation never changes the result.

**Unknown buyer companies.** Flagged in the inbox and the review header, with a create-company flow pre-filled from the signature and the delivery location, so the preference can be linked to a contact before upload.

**Validate & upload.** One action that runs the format checks, blocks only on invalid values, duplicates within the email or a missing company, and otherwise writes the rows. Designed behaviour: an exact repeat of an existing preference refreshes its "last confirmed" date instead of creating a duplicate; any difference adds a new row; a buyer's "no longer needed" is shown as a proposed retirement that the reviewer confirms.

**All preferences.** Designed as a registry view of everything in the system, grouped by buyer, with a freshness status based on when the buyer last confirmed, and a "send refresh email" action from the preferences mailbox whose reply lands back in the inbox.

**Logging calls.** Sales leadership ruled out recording or transcribing calls. The agreed alternative: a typed-notes form that goes through the same extraction and review as an email, so a phone conversation can still become a preference without anyone being recorded.

## How domain knowledge was encoded

Two kinds of knowledge had lived only in my head:

- **Deriving the product form.** Buyers rarely name the form. Which dimensions they give — and their relative sizes — tells you whether they mean coils, slit coils, sheets, heavy plates, bars, tubes or hollow sections. I wrote this as a decision rule the tool applies whenever the form is not stated, and marks the result as inferred. When the form *is* stated, the rule may only raise a warning.
- **Splitting one request into rows.** The template stores several attributes as single-choice per row (form, finish, surface, coating mass, certificate, quality tier) and others as multi-value (grade, dimensions). A coating range expands into the catalogue's standard values; alternatives in a single-choice attribute become separate rows; an alternative spec inherits only what the buyer explicitly states for it. Writing this down exposed how many implicit decisions I had been making.

A third layer was vocabulary: trade abbreviations for certificates and coil dimensions, German and English finish terms, quality-tier shorthand. Each lives in one editable place so a wrong mapping becomes a one-line correction that applies everywhere.

## Target workflow

```mermaid
flowchart LR
    A[Buyer email or forward] --> B[Mailbox watcher]
    B --> C[AI extraction]
    C --> D{Complete and consistent?}
    D -- yes --> E[Review by exception]
    D -- no --> F[Flag fields / request clarification]
    F --> G[Buyer reply in same thread]
    G --> C
    E --> H[Validate & upload]
    H --> I{Already exists?}
    I -- exact match --> J[Refresh last confirmed]
    I -- new --> K[Create preference]
    I -- withdrawn --> L[Propose retirement, human confirms]
    J & K & L --> M[Matching engine]
```

## Key decisions and trade-offs

1. **Dense grid, not one card per preference.** Thirty near-identical rows are faster to scan in a grid than in cards; grouping by form and hiding always-empty columns keeps it readable.
2. **Flags are computed, not self-reported.** The model is not asked how confident it is; the tool checks whether each value has a source phrase in the email and whether it fits the template. Cheaper, and more honest.
3. **Nothing mandatory.** I dropped required fields after seeing how often buyers omit them. Blocking would have pushed work back to the spreadsheet.
4. **Append-only writes with explicit retirement.** Agreed with my manager: silent updates or deletions would make matching unpredictable. An exact repeat refreshes a date; everything else is a human decision.
5. **A standalone build before integration.** I built the module in my own stack first, proving the email connection and extraction quality, and planned the merge into the trading app with the backend engineer as a separate step. The UI shell was expected to be re-skinned on merge, so I matched the design system but did not polish beyond it.
6. **Calls as typed notes, not recordings.** Privacy over completeness, decided together with sales leadership.
7. **Rules over patches.** Every extraction error became a universal rule or vocabulary entry, never a special case for one email.

## Challenges and how I solved them

- **Extraction quality dropped when I moved off the no-code tool.** The output suddenly contained raw German terms and wrong columns. The cause was that the no-code setup had carried a second, larger instruction set I had not transferred. Lesson: inventory every piece of context before porting an AI workflow.
- **The vocabulary gap.** Even the full instructions never stated the allowed values per attribute; my manual corrections had hidden this. Making the value lists and trade glossary explicit fixed it for every future email.
- **Row explosion.** Single-choice attributes multiply rows quickly. I kept the behaviour (the template requires it) and opened a discussion with engineering about storing ranges and expanding them at matching time.
- **Thread semantics.** Buyers' replies override earlier messages and our own offers must never be stored as their preference; the instructions and the thread view make the difference visible to the reviewer.

## Status

**Built and used**
- Phase 1 automation (mailbox watcher → LLM extraction → spreadsheet → chat notification → manual check → upload), in daily use for months.
- The extraction instruction set and its vocabulary layer.

**Working prototype**
- High-fidelity click-through prototype of the whole module, reviewed by the team.
- Running application: mailbox polling, automatic extraction, inbox dashboard, review workspace with source highlighting, inline editing, row actions and audit trail, form-vs-dimension warnings, translate-to-English, request-clarification emails with threaded replies.

**Designed / planned, not yet built**
- Validate & upload into the platform with exact-match refresh and proposed retirement; export to the admin tool as an interim path.
- The "all preferences" registry with freshness status and refresh emails.
- Logging calls as typed notes; create-company integration with the platform's company records; import of historical preferences; merge into the trading application.

## Impact

Phase 1 removed most manual transcription and made interpretation consistent across emails; corrections became the exception. Phase 2 collapses five tools into one screen, makes every value traceable to its source sentence, records who changed what, and removes the dependency on a single person, which was the operational risk that motivated the module. The encoded rules are now reusable by anyone, including account managers entering preferences by hand.

## What I learned

- An AI workflow's quality lives in everything around the model: the instructions, the vocabulary, the review step, the data format. Change one and you must re-verify the rest.
- Expert knowledge is only valuable to a system once it is written down as rules with examples; the act of writing exposed decisions I did not know I was making.
- "Review before run" scales: I reviewed every AI-generated change against acceptance criteria written in advance, and that discipline caught more than tests did.
- Stakeholder rules (append-only writes, no call recording) are product requirements, not constraints to work around.

## Tech stack

Make, Google Sheets, Slack, Retool (Phase 1). Node.js, Express, SQLite, Vite, vanilla JavaScript, IMAP/SMTP, Claude API, Claude Code, Git/GitHub (Phase 2). Mermaid for diagrams.

## What I'd build next

Range-based storage for coating and surface attributes with expansion at matching time; attachment parsing (spreadsheets, PDFs) as an extraction source; a buyer-history panel to spot recurring requirements; and, once consent and legal questions are settled, an agent that proposes prospective buyers for current inventory.
