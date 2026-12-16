
# 🤖 AI Business Automation

### Debos Sovereign Enterprises
*Her Strength. Our Legacy.*

![Version](https://img.shields.io/badge/Version-1.1-blue)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![AI Agents](https://img.shields.io/badge/AI%20Agents-8-green)

## 📌 Project Overview

An independently developed multi-agent AI automation system designed to research, evaluate, and develop online business opportunities through automated workflows, API integrations, and structured reporting.

**Started:** November 30, 2026  
**Version:** 1.1  
**Status:** In Development

## 🤖 AI Agent Team

| Agent | Role |
|---|---|
| Scout | Business Research Analyst |
| Atlas | Business Strategist |
| Athena | Product Developer |
| Apollo | Marketing Specialist |
| Hermes | Sales Agent |
| Midas | Financial Analyst |
| Argus | Quality Control Analyst |
| Zeus | Operations Manager |

Each agent performs a specialized task, saves its findings to Google Sheets, and automatically passes its report to the next agent.

## 🛠️ Technologies

- n8n
- Node.js
- Google Gemini API
- Tavily Search API
- Google Sheets
- Google Cloud OAuth 2.0
- JSON
- GitHub
- Windows 11

## 📊 System Architecture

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

- Eight interconnected AI agents
- Automated daily workflow execution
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

The project has expanded from a single research agent into an eight-agent automated business planning system.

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

### Next steps and limitations

- Add recovery for interrupted or partially saved revision runs.
- Add concurrent-execution protection, error recovery and intermediate status verification.
- Strengthen source verification and quality criteria.
- Integrate remaining agents into task-specific dispatch and build a visual command center.
- Plan Vulcan (AI Software Engineer) and Calliope (Digital Content Creator) as future agents; neither is implemented yet.

The new workflows remain unpublished test prototypes. No autonomous spending, publishing or commercial launch is authorized. No credentials, internal workflow identifiers or private spreadsheet data are included in this update.

## 📚 Technical Skills Demonstrated

- AI agent development and orchestration
- Workflow automation
- API integration and authentication
- JSON data transformation
- Prompt engineering
- Error handling and troubleshooting
- System integration testing
- Credential management
- Technical documentation
- GitHub version control
- Full-stack web application prototyping
- JavaScript, HTML, CSS and Google Apps Script
- Financial data modeling and responsive interface development

## 🚀 Development Roadmap

- [x] Configure local n8n environment
- [x] Integrate external APIs
- [x] Develop eight specialized AI agents
- [x] Connect automated workflows
- [x] Implement centralized reporting
- [x] Implement quality decision validation
- [x] Complete initial end-to-end testing
- [x] Test bounded revision loop and permanent revision history
- [x] Verify sequential duplicate protection
- [ ] Implement concurrent execution protection and recovery
- [x] Create workflow backups
- [ ] Verify scheduled execution reliability
- [x] Develop first business product prototype
- [ ] Implement customer authentication and data isolation
- [ ] Complete product beta and commercial readiness testing
- [ ] Implement marketing and sales strategies
- [ ] Explore cloud deployment

## ⚠️ Current Limitations

The system requires a running local n8n environment and is subject to API rate limits. AI-generated recommendations require human review. Production reliability and commercial performance have not yet been established.

## 📂 Documentation

Additional development notes and troubleshooting records are available in the [documentation folder](documentation/).

## 🎓 About the Developer

Rowan University graduate with a Bachelor of Science in Computing & Informatics and a minor in Cybersecurity.

This independent project demonstrates my practical experience with artificial intelligence, automation, API integration, and cybersecurity while developing technology solutions for real-world business applications.

---

*Always learning. Always building. Always improving.*
