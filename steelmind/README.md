# SteelMind — an AI steel-intelligence assistant for traders and operations

**SteelMind is an AI-powered steel-knowledge platform that I conceived, designed and built to answer the questions traders and operations people ask every day: what a grade really is, what it can be substituted with, what a coating or surface code means, whether a certificate fits an order, and what the market is doing. It combines a grade finder, a certificate analyser, a multi-thread conversational workspace with live web search and source linking, a market view, and a curated knowledge base. I built it as an operations specialist using AI-assisted development, evaluated it in two benchmark rounds against leading general AI models, and documented honestly what worked and what didn't. This case study covers the product thinking, the build, the evaluation and the lessons.**

> Built during my time at a B2B steel trading marketplace. This case study describes my product, design and evaluation work. It contains no source code, prompts, data structures or company data.

---

## Process: before → after

| | Before | After (as designed and built) |
|---|---|---|
| **Finding an answer** | Ask a senior colleague, search standards PDFs and datasheets, or use a general AI tool and double-check it | Ask SteelMind in plain language and get a steel-specific answer with its sources |
| **Grade questions** | Manual look-ups across standards to find equivalents and differences | Grade finder and side-by-side comparison, with approximate equivalences flagged |
| **Certificates** | Read and compare against requirements by hand | Upload, automatic extraction and comparison, with invalid documents rejected |
| **Knowledge** | In experienced people's heads and scattered documents | One shared assistant grounded in a curated knowledge base |
| **Onboarding** | Long ramp-up for new team members | Self-service answers from day one |
| **Quality** | Unknown how reliable AI answers were for steel | Measured in two benchmark rounds against leading AI models |

---

## At a glance

| | |
|---|---|
| **What** | An AI assistant for steel grades, coatings, surfaces, standards, equivalents, certificates and market context |
| **Intended users** | Traders and operations staff first; later anyone in the steel industry through an external version |
| **My role** | Idea, product design, domain logic, UX, build (AI-assisted), deployment, analytics, evaluation |
| **Built** | Spring 2026, followed by evaluation rounds and iterations through the year |
| **Status** | Working platform; some modules hidden, knowledge-base answers paused (see Status) |
| **Principle** | Domain accuracy and traceable sources over fluent-sounding answers |

---

## The problem

Steel is a domain where a single character matters. A grade designation, a coating code, a surface finish, a tolerance class or a standard edition can change what material you are actually buying or selling. The knowledge that makes people fast at this lives in experienced heads, scattered standards documents, supplier datasheets and old emails.

For traders and operations staff this meant constant interruptions: asking a colleague, searching PDFs, or guessing. For newer team members it meant a long ramp-up before they could answer a customer confidently.

General AI chatbots looked like the obvious fix, but they weren't reliable enough for this domain:

- **They answer fluently even when they are wrong.** In steel, a confident wrong number is worse than "I don't know".
- **They blur standards**, mix up equivalents between grade systems and invent plausible mechanical properties.
- **They don't know which source is authoritative** for the business, and rarely show where an answer came from.
- **They have no context** for the company's own terminology and the way traders actually phrase questions.

---

## Where the idea came from

In my own daily work I regularly used general AI assistants to look up steel information — grade meanings, equivalents, coating codes, production questions. They saved time, but I constantly had to double-check their answers. That raised a simple question: what if there were an assistant that worked like ChatGPT or Claude, but **only for the steel industry**, built to give precise, domain-correct answers instead of generic ones? I proposed SteelMind as an AI project I would build and hand over to the team.

## The vision

SteelMind was designed from the start as a **generic platform for the whole steel industry**, not just an internal helper.

- **Internally**, it would become the team's first stop for steel knowledge: ask in plain language, get an answer that is correct, scoped to the question and traceable to a source — shortening the time from "what does this mean?" to a confident decision and taking load off senior colleagues.
- **Externally**, the same platform could be offered to anyone in the industry — traders, buyers, mill staff, newcomers — as a steel-specific alternative to general AI assistants, with the option of commercialising it as a product.
- **As a community**, it would connect people with experienced industry experts through Expert Connect (see below), combining AI answers with human expertise.

---

## My role

I owned the project end to end. I identified the need from my daily operations work, defined the scope and principles, designed the user experience, wrote the domain rules that shape answers, built the application with AI-assisted development, deployed it, set up usage analytics, and designed, ran and presented the evaluation to management.

I am an operations and process specialist, not a software engineer, so my workflow was deliberate: I specified each change, reviewed it before running it, tested locally, and only then released. Claude Code was my implementation tool; every product and design decision was mine.

---

## Product principles

1. **Grounded over fluent.** Where a trusted source exists, the answer is built on it and says so.
2. **Domain accuracy over coverage.** Better to answer less and be right than to answer everything and be plausible.
3. **Show your sources.** Web-derived answers link to where the information came from.
4. **Say what you don't know.** Missing data produces an honest gap, not an invention.
5. **Answer the question asked.** Short, structured, relevant; no padding.
6. **Fit the user's working life.** Conversations are organised, searchable and persistent — the way people actually work.
7. **Security by default.** Credentials and keys never live in the browser.

---

## How it works

### Grade finder and comparisons
The user types a grade or a rough description. SteelMind identifies the grade family, explains what each part of the designation encodes, lists typical characteristics and common equivalents across standards, and flags where an equivalence is only approximate. Two grades can be compared side by side, so the user sees where they differ and whether a substitution is realistic.

### Certificate analyser
The user uploads a material certificate. The system extracts the key declared properties, checks whether the document is plausibly a valid certificate at all, and compares its content against the requirements the user provides. I added the validation step after early tests showed that an irrelevant document could be reported as compliant; SteelMind now declines to give a verdict on documents that are not real certificates.

### Conversational workspace
The main interface is a chat with multiple threads, similar to the AI assistants people already know:

- **Answer depth on demand** — from a quick answer to a more reasoned one.
- **Visible thinking state** for every answer level, so a slow answer never looks like a frozen screen.
- **Automatic topic grouping** of conversations (for example grades, coatings, manufacturing, dimensions, sustainability, trade and market).
- **Topic-switch suggestions** — if a conversation drifts, SteelMind suggests moving to a better-suited thread instead of forcing it.
- **Attachments** — images and documents can be added to a question, and their previews persist in the history.

### Live web search with source linking
For questions about current events, prices or regulations, the assistant searches the web and links the sources it used, so the user can check them.

### Market Pulse
A dedicated market view for traders who want the background behind a movement rather than a single data point, built on the same search capability.

### Expert Connect
A networking module for the external, industry-wide version of the platform. Registered users could browse profiles of experienced professionals who have worked in the steel industry for many years and connect with them directly — for example a newcomer looking for guidance, or anyone wanting to discuss trade-offs, tariffs, production, mills or material questions that need human experience rather than an AI answer. The aim was to make SteelMind not only a source of answers but a place where steel expertise meets. The interface was built but hidden until the platform opened to external users.

### Knowledge base
Behind the chat sat the company's internal steel knowledge base — structured industry information collected from market participants such as traders and mills, originally built for the company's own software products. Connecting it to SteelMind gave the assistant authoritative, steel-specific grounding that general AI tools don't have. Questions are first cleaned and then matched against it using both meaning-based and keyword matching. When the knowledge base has something relevant, the answer treats it as authoritative; when it doesn't, the system falls back to general knowledge and says so.

### Design and usability
After the first internal use, I led a full readability overhaul: a consistent light theme defined centrally so every screen follows the same contrast and spacing rules. I also simplified navigation by hiding modules that weren't ready rather than showing half-finished features.

---

## How a question becomes an answer

```mermaid
flowchart LR
    A[User question] --> B[Clean and classify]
    B --> C{Needs current information?}
    C -- Yes --> D[Live web search]
    C -- No --> E[Knowledge base lookup]
    D --> F[Assemble context]
    E --> F
    F --> G[Generate answer]
    G --> H[Show answer with sources]
    H --> I[Save to conversation]
```

The verification step that would check answers against trusted sources before showing them was designed but not built (see "What didn't go as planned").

---

## Evaluating it

I didn't want to grade my own work generously, so I treated evaluation as a product in itself and ran it in **two rounds**.

**Round 1 — a focused benchmark.** A smaller set of steel-domain questions sent to SteelMind and two leading general AI assistants, to get a first honest baseline.

**Round 2 — an expanded benchmark for management.** A larger question set with a target set in advance: SteelMind should beat the latest general models on steel questions.

**Question selection.** Realistic questions across the areas users actually ask about: grade identification, equivalents, coatings and surfaces, standards, dimensions and tolerances, and market context. I deliberately included questions where a wrong answer looks convincing, and later added questions that do not depend on the knowledge base, so the test stayed fair when the knowledge base was no longer available.

**Comparison and scoring.** The same questions went to all three systems and answers were collected without labels. Each answer was scored against a rubric covering factual accuracy, completeness, relevance, clarity and honesty about uncertainty. I scored in a separate session from the one that produced the answers and reviewed my own scoring for bias.

**Reporting.** I presented the results to management as a branded report and an interactive dashboard, so the comparison could be explored question by question rather than reduced to one headline number.

**Results.** In the first round, SteelMind finished just behind the strongest general model and ahead of the other. In the expanded round, the three systems again finished close together; SteelMind did not reach the target of beating the latest models. Its advantage appeared where the knowledge base had relevant material and where domain framing mattered. It fell behind on answers that were longer than needed and on invented specifics in numerical properties.

**Conclusion.** A well-prompted general model is a strong baseline, so a domain product only earns its place through grounding and verification, not through branding or interface. The numerical hallucinations were the most important finding, because they are exactly the failure mode the product was meant to prevent.

---

## Key decisions and trade-offs

1. **Hybrid retrieval instead of one method.** Meaning-based search alone missed exact codes; keyword search alone missed natural language. Combining them gave better coverage, at the cost of more tuning.
2. **Knowledge base as authoritative, not optional.** Telling the model to prefer it produced more consistent answers, but made answer quality directly dependent on the quality of the underlying data.
3. **Moving secrets to the server.** I removed credentials from the browser entirely, routing all model calls through a server. It cost time late in the project but was the right call before anyone else used the tool.
4. **Automatic topic grouping instead of manual folders.** Users don't organise things, so the tool did it for them — with a gentle suggestion rather than an automatic move when a conversation changed subject.
5. **Hiding unfinished modules instead of deleting them.** Market Pulse and Expert Connect stayed in the code but out of the navigation, so the product looked honest and focused while keeping the work available.
6. **Visible thinking state for every answer level.** Slow answers feel broken without feedback; consistency mattered more than saving a little interface effort.
7. **Evaluating against general models, not against nothing.** Less flattering, but it gave the project an honest definition of "better".

---

## What didn't go as planned

- **Adoption.** Building a tool is not the same as getting it used. I did not secure the embedding in daily workflows that an internal tool needs, and usage never became part of the team's routine.
- **The knowledge base was redesigned.** The company later restructured its internal knowledge base, and the version SteelMind was connected to was replaced. Without it, answer quality dropped and the assistant fell back on general model knowledge — which is where hallucinated specifics appeared. Integrating the new knowledge base needed time and the engineering team's support, and at that point I was moved on to higher-priority projects (invoice and listing automation), so SteelMind was not reconnected before I left.
- **No verification layer.** I designed, but did not build, a step that checks numeric and standards-based claims against trusted sources before showing them. Without it, the product relied on instructions to the model rather than on enforcement — and instructions are not a guarantee.
- **Thin data.** Even when the knowledge base was available, many entries lacked descriptions, so natural-language questions often missed while exact codes hit. That was a data-quality problem, not an interface problem.

---

## Status

**Built**
- Grade finder and grade comparison
- Certificate analyser with document validation
- Multi-thread conversational workspace with answer depths, thinking states, topic grouping and topic-switch suggestions
- File and image attachments in conversation
- Live web search with linked sources
- Knowledge-base integration with hybrid retrieval (while a knowledge base was available)
- Sign-in, sign-out, conversation history and usage analytics
- Readability redesign with a central theme
- Two benchmark rounds against general AI models, with a report and interactive dashboard

**Built but paused or hidden**
- Market Pulse — hidden from navigation until ready
- Expert Connect — built for the external version, hidden until the platform opened to external users
- Knowledge-base-backed answers — paused after the company's knowledge base was redesigned

**Designed / planned, not yet built**
- Verification layer that checks claims against trusted sources
- Integration of the redesigned knowledge base
- Scheduled market digest delivered to the team's chat
- Feedback ratings and a copy-answer button
- Batch certificate upload
- An external, industry-wide version with registration, Expert Connect and a possible commercial model (pending a business decision)

---

## Timeline

| Period | Milestone |
|---|---|
| Spring 2026 | Idea, design and build of the first version; launch with knowledge base |
| Mid 2026 | First benchmark round against general AI models |
| Later 2026 | Readability redesign, security hardening, hiding of unfinished modules |
| Later 2026 | Expanded benchmark round presented to management; company knowledge base redesigned |
| Later 2026 | My focus moved to higher-priority automation projects; SteelMind paused |
| Next step | Integration of the redesigned knowledge base and a decision on an external version |

---

## Impact

SteelMind demonstrated that a domain-specific assistant could come close to a leading general model on steel questions and could beat it where grounded data existed. It made AI failure modes concrete for the team, gave us a shared vocabulary for discussing AI reliability, and produced a reusable evaluation method that can be applied to any future AI tool. Its limits were just as valuable: they showed that grounding data and verification matter more than the model or the interface.

---

## What I learned

- **Grounding is the product.** The model is a commodity; the trusted data and the checks around it are what differentiate.
- **Hallucination hides in precise-looking details.** The most dangerous errors were specific numbers in confident tables, not vague statements.
- **Evaluation must be designed against your own bias.** Blind scoring, separate sessions and fair question sets kept me honest.
- **Set the target before the test.** Deciding in advance what "better" meant made the result meaningful, even when we missed it.
- **Internal AI tools need an adoption plan from day one.** A tool nobody opens has no impact, however good the answers are.
- **A product that depends on one data source is fragile.** Losing the source degraded everything built on it.

---

## What I would do differently / build next

- Build the verification layer first, before adding more features.
- Own the knowledge base's data quality from the start, with a clear owner and a way to flag gaps.
- Start with one workflow people already do daily and embed the tool there, instead of a general-purpose destination.
- Force a source and a timestamp on every market answer, and refuse numeric specifications that can't be sourced.
- Define adoption goals and feedback loops before launch.

---

## Tech stack

React, Vite, Tailwind CSS, Node.js and Express (server-side proxy for all model calls), a large language model API with web search, a vector-enabled relational database for hybrid retrieval, PostHog for analytics, Vercel and Railway for hosting. Built with Claude Code as an AI pair programmer.
