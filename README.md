# CSR Auditor using n8n — WhatsApp Chat Explorer 2.0

**Portfolio showcase • Source code and production workflows are private**

A Chrome extension and n8n automation project built to review counselor WhatsApp conversations, organize AI-assisted audit jobs, and deliver structured PDF reports through Gmail and browser download history.

> **Demo-only repository:** This public repository contains project documentation, selected workflow screenshots, an illustrative UI and a **synthetic** sample PDF. It deliberately contains **no working extension code, no n8n workflow JSON, no live credentials and no customer chats.**

![Illustrative extension interface](assets/extension-ui-synthetic.png)

## What it does

- Captures relevant WhatsApp Web conversations using a Chrome Manifest V3 extension.
- Lists available chats and excludes unread conversations from auditing.
- Separates chats requiring manual review, including unavailable text/voice/call evidence, from unread exclusions.
- Submits audit jobs through authenticated n8n webhooks and stores job state in **n8n Data Tables** (no custom SQL database or backend server).
- Processes queued requests through a scheduled **20-minute** selection approach with Gemini API batching, retries and fallback logic.
- Builds counselor-named audit PDF reports with lead classifications, management insights and manual-review reasons.
- Delivers PDFs through n8n Gmail and supports checking/downloading reports from Chrome download history.

## Architecture

```mermaid
flowchart TD
  A[WhatsApp Web] --> B[Chrome Extension / Manifest V3]
  B --> C[n8n Workflow 1 / Submit & Validate]
  C --> D[(n8n Data Table / Job Queue)]
  D --> E[n8n Workflow 3 / 20-min Scheduling]
  E --> F[Gemini Analysis / Batches & Recovery]
  F --> G[PDF Report Generation]
  G --> H[Gmail Delivery]
  G --> D
  D --> I[n8n Workflow 2 / Authorized Status & Download]
  I --> B
```

### Tech stack

JavaScript · Chrome Extensions Manifest V3 · WhatsApp Web DOM · n8n · n8n Data Tables · Gemini API · Gmail integration · PDF generation

**Architecture note:** This is the n8n-only **V2.0** project. It does **not** include FastAPI, PostgreSQL, a separate backend database, or the unrelated CSR desktop synchronization app.

## Workflow overview

| Workflow | Responsibility |
|---|---|
| Queue 1 — Submit | Receives and validates audit submission; saves an accepted job |
| Queue 2 — Status / Download | Checks authorization for status/PDF retrieval |
| Workflow 3 — Gemini / PDF / Email | Selects work, processes batches, generates PDF, records delivery outcomes |

### Workflow 1 — Submit

![Submit workflow](assets/workflow-submit.png)

### Workflow 2 — Status & Download

![Status workflow](assets/workflow-status.png)

### Workflow 3 — AI analysis, PDF and email

![Processing workflow](assets/workflow-processing.png)

## Demonstration report

[View synthetic sample audit PDF](assets/synthetic-audit-example.pdf)

*The sample is invented to demonstrate report structure. Actual reports, including the submitted 138-chat report, have not been uploaded to protect personal and company information.*

## Engineering challenges addressed

- Preventing unread chats from being confused with *Needs Review* conversations.
- Avoiding unnecessary WhatsApp chat reads during list loading.
- Managing bursts of counselor audit submissions with a centralized n8n job queue.
- Recovering from Gemini API overload (503), unavailable models, and partial batch failures.
- Correcting n8n field expressions, queued job state, and missing node connections.
- Keeping report delivery and download history aligned to counselor/job references.

## Quality and limitations

This repository is a **project showcase, not an independently certified production system**. Screenshots show architecture and UI, not a complete security or scale audit. AI classifications should be validated against real source conversations before decisions. A reviewed real report showed a metric-reconciliation discrepancy, so count reconciliation and summary consistency remain important QA checkpoints. Shared extension webhook credentials should not be considered employee-specific access control. WhatsApp Web UI changes can impact extraction.

## Availability and usage

The complete working implementation, proprietary source code and n8n workflows are intentionally maintained in a **private repository**. No first-party source license or general permission for reuse is granted here. Third-party libraries, brands and product names remain owned by their respective holders.

**Copyright © 2026 — All rights reserved by the applicable rights holder.** Public demonstration subject to company approval.
