
# 🤖 AI Business Automation

### Debos Sovereign Enterprises
*Her Strength. Our Legacy.*

![Planning baseline](https://img.shields.io/badge/Planning%20baseline-1.1-blue)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![AI Agents](https://img.shields.io/badge/AI%20Agents-10-green)

## 📌 Project Overview

An independently developed multi-agent AI automation system designed to research, evaluate, and develop online business opportunities through automated workflows, API integrations, and structured reporting.

**Started:** November 30, 2026  
**Original planning baseline:** 1.1  
**Current development milestone:** Step 91 — Operations Pilot  
**Status:** In Development — internal testing

## 🤖 AI Agent Team

| Agent | Role |
|---|---|
| Scout | Business Research Analyst |
| Atlas | Business Strategist |
| Athena | Product Developer |
| Calliope | Digital Content Creator |
| Vulcan | AI Software Engineer |
| Apollo | Marketing Specialist |
| Hermes | Sales Agent |
| Midas | Financial Analyst |
| Argus | Quality Control Analyst |
| Zeus | Operations Manager |

The original eight-agent planning pipeline is complemented by a ten-role internal coordination workflow. Agent reports are handed between workflow stages; test task records and selected results are tracked in Google Sheets. New product and operations workflows enforce separate owner-approval boundaries.

## 🛠️ Technologies

- n8n
- Node.js
- Python (local PDF engines and operations controllers)
- SQLite (local operations state)
- ReportLab and pypdf (PDF creation and validation)
- Google Gemini API
- Tavily Search API
- Google Sheets
- Google Cloud OAuth 2.0
- JSON
- GitHub
- Windows 11

## 📊 Original Scheduled Planning Architecture (V1.1)

```mermaid
flowchart TD
    A[Daily Schedule Trigger] --> B[Scout - Research]
    B --> C[Atlas - Strategy]
    C --> D[Athena - Products]
    D --> E[Apollo - Marketing]
    E --> F[Hermes - Sales]
    F --> G[Midas - Finance]
    G --> H[Argus - Quality Control]
    H --> I[Zeus - Operations]
    I --> J[Human Review and Approval]
```

## ⚙️ Key Features

- Ten specialized AI roles (including the original eight-agent planning pipeline)
- Original scheduled planning pipeline and a separate read-only hourly operations pilot
- Real-time web research capabilities
- Centralized Google Sheets reporting
- Automated agent-to-agent data transfer
- Quality decision validation
- API usage and cost management
- Human approval safeguards
- Versioned workflow backups

## 🔐 Security & Quality Control

- Credentials managed securely through n8n.
- OAuth 2.0 authentication for Google services.
- Sensitive information excluded from public documentation.
- Missing or invalid quality decisions default to NEEDS REVISION.
- Human approval required for purchases, payments, and product launches.
- AI-generated reports require human verification.

## 📸 Original Scout Workflow

![Scout AI Agent Workflow](scout-workflow.png.png)

The project expanded from a single research agent into an eight-agent planning system, and subsequently into a ten-role internal coordination test.

## 📱 First Product — DSE GigProfit Pro

*Know Your Miles. Know Your Money.*

A mobile-friendly gig-driver financial management web application developed from the business planning initiative.

**Product version:** V1.5 — private prototype

- Delivery earnings, mileage and expense tracking
- Delivery offer profitability calculator
- Financial performance, platform earnings and daily trends
- Weekly and monthly profit goals
- Responsive HTML/CSS interface with JavaScript and Google Apps Script backend

The original scheduled AI automation baseline remains V1.1; GigProfit Pro has its own release history. Initial scheduled automation execution succeeded, but long-term reliability remains unverified. Customer accounts, per-user data isolation and production security testing are planned before commercial launch.

[Read the GigProfit Pro development log](documentation/gigprofit-pro-development-log.md).

## December 16, 2026 — Human-approved task orchestration

A separate, manually triggered test workflow now coordinates task-specific research and quality review alongside the original scheduled pipeline.

```mermaid
flowchart TD
    Z[Zeus: propose tasks] --> T[Google Sheets task tracker]
    T --> H[Owner approval]
    H --> D[Manual test dispatcher]
    D --> S[Scout: assigned research]
    S --> A[Argus: quality review]
    A --> R[Save report, review and final status]
    R --> H2[Owner review or revision]
```

### Verified milestones

- Structured task records with unique identifiers, agent assignments, priorities, dependencies, approval fields and timestamps.
- Read-only owner approval filtering and rejection of empty Scout assignments.
- End-to-end simulated Scout-to-Argus dispatch with task identity preserved.
- Google Sheets update nodes configured for targeted status and result writes.
- Final status and both reports persisted for one approved test task; the other five task records remained unchanged.
- Sequential duplicate execution rejected before agent calls or spreadsheet writes.

The saved quality decision was NEEDS REVISION: the research lacked five specific competitors and direct source links. This demonstrates successful orchestration, not verified market research.

### Bounded revision loop and permanent audit history

A separate manual revision dispatcher retrieves an eligible owner-approved task and passes the previous report and Argus feedback to Scout. Argus reviews the revised deliverable. A second revision is allowed only after NEEDS REVISION; PASS or FAIL stops the loop. After two attempts, control returns to the owner.

```mermaid
flowchart TD
    T[Eligible saved task] --> G[Check existing revision history]
    G -->|Already exists| O[Stop for owner review]
    G -->|No history| S[Scout revision 1]
    S --> A[Argus review 1]
    A -->|NEEDS REVISION| S2[Scout revision 2]
    S2 --> A2[Argus review 2]
    A -->|PASS or FAIL| H[Save revision history]
    A2 --> H
    H --> O
```

**Test evidence (December 16, 2026):**

- Live first-revision test returned PASS and skipped the second attempt.
- A deterministic mock test of the two-attempt limit succeeded, as reported by the operator.
- A subsequent live storage test reached two revisions, both marked NEEDS REVISION, and saved the original report and both revisions in a separate Google Sheets history tab.
- Spreadsheet readback confirmed three distinct revision IDs, research reports, quality feedback, timestamps, execution identifiers and pending owner approval.
- A sequential rerun stopped at the duplicate guard before agent calls or writes. Spreadsheet readback confirmed exactly three records with unchanged identifiers and timestamps.

These results demonstrate bounded orchestration and persistence, not independently verified research accuracy or production readiness. The original task tracker result is retained separately. The test workflows remain unpublished.

### Next steps and limitations (as of December 16)

- Add recovery for interrupted or partially saved revision runs.
- Add concurrent-execution protection, error recovery and intermediate status verification.
- Strengthen source verification and quality criteria.
- Integrate remaining agents into task-specific dispatch and build a visual command center.
- At that point, Vulcan (AI Software Engineer) and Calliope (Digital Content Creator) were planned additions; see the December 17 coordination milestone below.

At that milestone, the new task-dispatch workflows remained unpublished test prototypes. No autonomous spending, product publishing or commercial launch was authorized. No credentials, internal workflow identifiers or private spreadsheet data are included in this update.

## December 17, 2026 — Secure digital product production and Operations Pilot (through Step 91)

### Digital Budget Planner: versioned PDF production

A six-page internal-test budget planner was produced by a local Python PDF engine with a separate owner-review step. The V3 and V4 builds use content hashes to bind approval to the reviewed draft and PDF hashes to identify generated artifacts. V4 adds fillable PDF form fields and printable worksheets; calculations are manual by design.

- V3: successful internal PDF generation, file validation, Google Sheets registry synchronization and idempotent rerun (no duplicate registry update or PDF).
- V4: separate versioned test artifact; content, PDF and form validation reported PASS by the internal engine/workflows. V3 records were preserved.
- Owner-reported sample entry/save/reopen tests on Windows, iPhone and Mac, with visual evidence of field entry on Windows and iPhone. A physical print test was reported successful; a first-page photo showed readable content with low-ink limitations.
- Full color print quality, comprehensive field-by-field testing and independently documented Mac persistence remain unverified. The final review remains NEEDS REVISION; internal test approval is **not** commercial release approval.

### Ten-role coordination and quality checkpoints

A full-team internal planning workflow completed ten checkpoints in sequence: Scout, Atlas, Athena, Calliope, Vulcan, Apollo, Hermes, Midas, Argus and Zeus. A follow-up evidence review by Argus and Zeus also completed. Both returned corrective planning for owner review; neither authorized dispatch, spending or release.

### Local Operations Pilot

A Python controller and SQLite state store reconcile a read-only Google Sheets task snapshot with a local operations dashboard. The hourly n8n monitoring workflow is distinct from agent execution.

```mermaid
flowchart TD
    M[Manual test] --> G[Scan gate]
    H[Hourly trigger] --> G
    G -->|Allowed| S[Read task tracker]
    G -->|Denied| X[Record skipped scan]
    S --> V[Validate snapshot]
    V -->|Valid| R[Reconcile local task routes]
    V -->|Invalid or failed| E[Record scan failure]
    R --> D[Local operations dashboard]
    D --> O[Owner review]
```

**Verified in the local environment (operator screenshots):**

- Manual run completed successfully, reading six tracker items and reconciling three project-specific tasks.
- A scheduled-mode test was correctly skipped with the schedule gate off; the owner subsequently enabled the gate.
- Existing work requiring revision and tasks with unresolved dependencies were held as BLOCKED, with reasons visible in the status output.
- Local dashboard displayed a current snapshot, zero eligible routes and zero authorized model calls/purchases.

The controller includes scan admission limits, local duplicate protection, a single active scan lease and fail-closed eligibility checks. Scheduled production execution has not yet been confirmed. The monitoring workflow performs no agent calls, Google Sheets writes, purchases, external notifications or product releases.

### Next milestone — controlled agent execution

- [ ] Verify an actual unattended hourly monitoring run.
- [ ] Implement a bounded dispatcher for eligible, explicitly approved tasks.
- [ ] Validate dependencies and agent handoffs before execution.
- [ ] Enforce per-run usage limits, spending authorization and interruption recovery.
- [ ] Route new work through Argus quality review and Zeus reporting.
- [ ] Verify end-to-end unattended execution with an owner stop control.

**Operating boundary:** This is an internal prototype, not a production-ready autonomous business. n8n and local services must remain running on the host PC. No product release, autonomous expenditure or external customer activity is authorized by the Operations Pilot.

## 📚 Technical Skills Demonstrated

- AI agent development and orchestration
- Workflow automation
- API integration and authentication
- JSON data transformation
- Prompt engineering
- Error handling and troubleshooting
- System integration testing
- Python HTTP services, SQLite persistence and local state reconciliation
- PDF generation, AcroForm validation and content-hash integrity checks
- Idempotency, scan admission controls and fail-closed workflow design
- Credential management
- Technical documentation
- GitHub version control
- Full-stack web application prototyping
- JavaScript, HTML, CSS and Google Apps Script
- Financial data modeling and responsive interface development

## 🚀 Development Roadmap

- [x] Configure local n8n environment
- [x] Integrate external APIs
- [x] Develop original eight specialized AI agents
- [x] Complete ten-role internal planning coordination
- [x] Connect automated workflows
- [x] Implement centralized reporting
- [x] Implement quality decision validation
- [x] Complete initial end-to-end testing
- [x] Test bounded revision loop and permanent revision history
- [x] Verify sequential duplicate protection
- [x] Implement single-active-scan and duplicate guards for the Operations Pilot
- [ ] Implement concurrent agent execution protection and interrupted-task recovery
- [x] Create workflow backups
- [x] Verify read-only manual task scan and local dashboard
- [x] Enable local hourly monitoring gate
- [ ] Verify unattended scheduled execution reliability
- [ ] Implement controlled automatic agent dispatch
- [x] Develop first business product prototype
- [x] Generate and validate versioned internal-test fillable PDF product
- [ ] Implement customer authentication and data isolation
- [ ] Complete product beta and commercial readiness testing
- [ ] Implement marketing and sales strategies
- [ ] Explore cloud deployment

## ⚠️ Current Limitations

The system requires a running local n8n environment and local Python services for newer workflows, and is subject to API rate limits. AI-generated recommendations require human review. The Operations Pilot is read-only; unattended agent dispatch, comprehensive device testing, production reliability and commercial performance have not yet been established.

## 📂 Documentation

Additional development notes and troubleshooting records are available in the [documentation folder](documentation/).

## 🎓 About the Developer

Rowan University graduate with a Bachelor of Science in Computing & Informatics and a minor in Cybersecurity.

This independent project demonstrates my practical experience with artificial intelligence, automation, API integration, and cybersecurity while developing technology solutions for real-world business applications.

---

*Always learning. Always building. Always improving.*
