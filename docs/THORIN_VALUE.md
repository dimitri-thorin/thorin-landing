# Thorin Platform — Value Proposition

**Platform:** Thorin  
**Tagline:** Run Your Organization From the Inbox  
**Version:** 1.0  
**Last Updated:** December 31, 2024  
**Status:** For CEO/CPO Review

---

## Table of Contents

1. [Executive Thesis](#executive-thesis)
2. [The Problem: Invisible Work](#the-problem-invisible-work)
3. [Why Now](#why-now)
4. [What Thorin Is](#what-thorin-is)
5. [What Thorin Is Not](#what-thorin-is-not)
6. [Platform Architecture](#platform-architecture)
7. [Design Principles](#design-principles)
8. [For Leaders: The Org Control Tower](#for-leaders-the-org-control-tower)
9. [Enterprise Use Cases](#enterprise-use-cases)
10. [Differentiation](#differentiation)
11. [Security, Privacy & Compliance](#security-privacy--compliance)
12. [Go-To-Market](#go-to-market)
13. [Measuring Impact](#measuring-impact)
14. [Roadmap](#roadmap)

---

## Executive Thesis

Thorin turns email—the world's most widely used business interface—into an **operational system of record**.

Leaders finally get real-time visibility, performance control, and accountability across the mission-critical processes that already happen in email:
- Approvals
- Vendor coordination
- Customer asks
- Recruiting loops
- Collections
- Escalations

**No new app for the org to learn. No behavior tax. Just measurable execution.**

Email still dominates knowledge work and keeps growing globally. The most important workflows live there—untracked and unaudited. Thorin instruments those workflows end-to-end, so leaders can:
- Set SLAs
- Spot bottlenecks
- Enforce ownership
- Prove outcomes

All straight from the inbox.

---

## The Problem: Invisible Work

### The Promise of Vertical SaaS

Vertical SaaS promised automation, reporting, and visibility. But it extracted a price: **structured data entry**. That adoption tax is why so many processes leak back into email threads and attachments.

### The Reality for Leaders

| Problem | Consequence |
|---------|-------------|
| No single source of truth for commitments made in email | Decisions get lost, context disappears |
| No SLA instrumentation across cross-functional threads | No accountability for response times |
| No leading indicators (cycle time, time-to-first-response, aging items) | Leaders react to problems instead of preventing them |
| No audit trail that matches what actually happened | Compliance gaps, finger-pointing |

### The Downstream Effects

- **CRM data quality issues**: Salespeople don't enter data, or enter it wrong
- **Manual admin burden**: Assistants and ops staff spend hours on email triage
- **Leadership blind spots**: Executives don't know what's happening until it's a crisis

Independent surveys repeatedly highlight CRM adoption and data-quality issues as persistent, costly challenges. The root cause: **requiring humans to do structured data entry**.

---

## Why Now

### 1. Email Is Still the Universal Work Surface

- **~4.6 billion** email users globally
- **~360-376 billion** emails sent daily (2024-2025 projections)
- Usage is **growing**, not shrinking

This isn't just marketing email. It's where operational work happens—especially outside of tech companies.

### 2. LLMs Can Infer Structure from Unstructured Text

Large language models now extract entities, classify intents, and infer actions with production-grade accuracy—**when constrained and reviewed**.

Recent studies show high agreement/accuracy rates for information extraction with human-in-the-loop approaches. Thorin unlocks the value promised by vertical SaaS **without the data-entry tax**.

### 3. Platform AIs Focus on Personal Productivity, Not Process Control

Outlook and Gmail now summarize threads and draft replies. Useful for individuals.

But they don't turn email into:
- An auditable process fabric
- A system with SLAs and ownership
- A reporting layer across teams

**Platform vendors are solving the wrong problem.** They're making individuals faster. Thorin makes organizations accountable.

---

## What Thorin Is

Thorin is an **email-native operations layer** that delivers automation, reporting, and accountability for teams and enterprises.

### Core Capabilities

| Capability | Description |
|------------|-------------|
| **Automation** | Detect intents, participants, and required actions in any thread; assign owners; set SLAs; auto-nudge; draft structured responses; update systems of record |
| **Reporting** | Real-time dashboards for cycle time, time-to-first-response, backlog aging, SLA attainment, on-time completion, bottlenecks by team/step, exceptions and risk |
| **Accountability** | Every commitment in email becomes a tracked work item with owner, due date, escalations, and audit log—without forcing users into a new app |

### Design Principle

**Most users never see a Thorin UI.**

They work inside their existing mail client. Thorin's visible surfaces are:
1. **Lightweight email affordances**: Labels, inline chips, smart replies
2. **Admin/leadership consoles**: Configuration, audit, and reporting

The people doing the work stay in Gmail. The people running the business get visibility.

---

## What Thorin Is Not

| What We're Not | Why |
|----------------|-----|
| **Personal inbox productivity** | Platform vendors will commoditize summaries and drafting. They'll ship it "for free." |
| **A new CRM** | We don't replace Salesforce. We instrument the work that happens before (and after) data enters a CRM. |
| **A support ticketing system** | We're not Zendesk. We're the operations layer that can feed into support systems. |

**The billion-dollar opportunity is enterprise process control, not personal productivity.**

---

## Platform Architecture

### Product Components

```
┌─────────────────────────────────────────────────────────────────┐
│                         THORIN PLATFORM                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │ SWITCHBOARD │  │   REPORTS   │  │  TEXTING    │              │
│  │             │  │             │  │   AGENT     │              │
│  │ Process     │  │ Leadership  │  │             │              │
│  │ Operator    │  │ Dashboards  │  │ Natural     │              │
│  │ Tool        │  │ & Analytics │  │ Language    │              │
│  │             │  │             │  │ Config      │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
│         │                │                │                      │
│         └────────────────┼────────────────┘                      │
│                          │                                       │
│  ┌───────────────────────┴───────────────────────┐              │
│  │              THORIN CORE ENGINE               │              │
│  │                                               │              │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐        │              │
│  │  │ Rules   │ │ Person  │ │Workflows│        │              │
│  │  │ Engine  │ │ Graph   │ │ Engine  │        │              │
│  │  └─────────┘ └─────────┘ └─────────┘        │              │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐        │              │
│  │  │   AI    │ │  SLA    │ │  Audit  │        │              │
│  │  │ Models  │ │ Engine  │ │  Logs   │        │              │
│  │  └─────────┘ └─────────┘ └─────────┘        │              │
│  └───────────────────────────────────────────────┘              │
│                          │                                       │
│  ┌───────────────────────┴───────────────────────┐              │
│  │              INTEGRATIONS                     │              │
│  │  Gmail │ Outlook │ Slack │ CRM │ ERP │ ATS   │              │
│  └───────────────────────────────────────────────┘              │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Switchboard

The process operator tool. Enables humans to triage, route, and track email-based work.

- **Mobile app**: Fast triage with swipe gestures
- **Web app**: Full configuration and workflow management
- **Playbook**: Routes, topics, people, SLAs, memories

See [SWITCHBOARD_VISION.md](./SWITCHBOARD_VISION.md) for detailed product vision.

### Rules Engine

How Thorin interprets email:
- **Screening rules**: Which senders to allow, block, mark private
- **Routing rules**: Where emails should go based on content, sender, topics
- **Priority rules**: What's urgent, what's informational
- **SLA rules**: Response time expectations by sender, topic, process

### Person Graph

The relationship layer:
- **External contacts**: Known vs unknown, VIP status, interaction history
- **Internal contacts**: Role, associated processes, response patterns
- **Organization mapping**: Which companies, what relationship to org

### Workflows Engine

Multi-stage process management:
- **Workflow definitions**: Stages, checklists, assignment logic
- **Instance tracking**: Where each item stands, who owns it
- **SLA enforcement**: Per-stage and end-to-end deadlines

### AI Models

- **Classification**: Intent detection, topic matching, urgency inference
- **Extraction**: Entities, dates, amounts, people
- **Suggestion**: Recommended routing, screening actions
- **Confidence scoring**: How certain the model is

### Reporting & Audit

- **Dashboards**: Real-time metrics, historical trends
- **Audit logs**: Every action, decision, and AI suggestion
- **Exports**: SIEM integration, compliance reporting

---

## Design Principles

### 1. Email-Native UX

Meet users where they are. Keep them in flow.

Most users never leave Gmail. Thorin adds lightweight affordances (labels, chips) without requiring app switches.

### 2. Admin & Leadership-First Analytics

Deep reporting and governance for people who run the business.

Process operators configure. Leaders monitor. Frontline workers just do their jobs.

### 3. No Behavior Tax

Zero required portal usage for most users. Opt-in add-ins for power users only.

We win adoption because we don't force structured data entry. Models infer it.

### 4. Human-in-the-Loop Reliability

Confidence scoring, review queues, and reversible actions.

AI assists but doesn't act autonomously until trust is earned.

### 5. Privacy-by-Design

Data minimization, policy-aware redaction, and differential access by role.

Confidential topics stay confidential. Role-based visibility enforced throughout.

### 6. Enterprise-Grade Security

SSO, SCIM, tenant isolation, encryption at rest/in transit, audit logs.

Roadmap includes SOC 2 Type II & ISO 27001.

---

## For Leaders: The Org Control Tower

Thorin gives executives and managers a control tower over email-based work.

### Execution Health

- Cycle time by process
- SLA attainment by team
- Throughput and volume
- Aging tails (items stuck too long)
- Rework/reopen rates

### Risk & Exceptions

- Stuck threads
- Missing approvers
- At-risk deadlines
- Unowned commitments

### Coverage

- % of critical processes instrumented
- Automated vs manual handling
- Conformance to policy

### Outcomes

Tie process metrics to business KPIs:
- Lead response time → conversion rate
- Collections follow-ups → DSO
- Vendor onboarding → time-to-first-PO
- Recruiting loops → time-to-fill

### Executive Protection

Beyond organizational control, leaders also gain a personal layer of protection and focus:
- Key processes and critical colleagues are elevated above the flood
- Lower-value noise is automatically suppressed or rerouted
- Executives can prioritize with clarity
- Digests summarize what matters

**The result**: A company that runs faster, with leaders who spend their time on the right work.

---

## Enterprise Use Cases

### Lead & Customer Response SLAs

- Identify inbound customer asks in shared inboxes
- Assign owner
- Track time-to-first-response
- Escalate at risk

### Collections & DSO

- Turn invoice reminder threads into programmatic cadences
- Surface at-risk accounts by aging
- Escalate by amount/age

### Vendor Onboarding

- Detect new vendor requests
- Checklist approvals through stages
- Collect artifacts
- Auto-update ERP when complete

### Recruiting Loops

- Track candidate progress from recruiter/hiring-manager threads
- Enforce feedback SLAs
- Compile packet for debrief

### Legal & Approval Chains

- Instrument contract reviews and approvals
- Clear owners and timestamps
- Retain compliant audit trail

### Incident & Escalation Routing

- Classify urgent customer escalations
- Route by product/region
- Enforce executive visibility

### Executive Support

- Screen executive inbox
- Route to appropriate teams
- Track draft requests and follow-ups
- Maintain 10-minute SLA

---

## Differentiation

### Process Control > Personal Productivity

| Platform Copilots | Thorin |
|-------------------|--------|
| Summarize and draft | Operationalize |
| Individual productivity | Team accountability |
| No SLAs | SLA instrumentation |
| No audit trail | Full audit log |
| No cross-team visibility | Enterprise dashboards |

### No New Glass

We avoid the industry's "agent-UI land grab."

Thorin uses the glass everyone already has—email—and still federates across Slack/Teams and apps.

### Zero Behavior Tax

Manual entry and poor data quality are the core failure modes of enterprise apps. Thorin removes both:
- Models infer structure from email
- No data entry required
- Quality improves over time through AI learning

---

## Security, Privacy & Compliance

### Data Isolation

- Per-tenant encryption
- Optional VPC-hosted or on-prem model serving for sensitive verticals

### Access & Scope

- Principle of least privilege
- Admin-configurable PII masking
- Role-based visibility throughout

### Auditability

- Immutable audit logs tied to messages, users, and actions
- Export to SIEM
- Permanent retention (configurable)

### Compliance Roadmap

- SOC 2 Type II
- ISO 27001
- Industry-specific attestations as needed

---

## Go-To-Market

### Ideal Customer Profile

Operations-intensive organizations where email is the default workflow glue:
- B2B services
- Manufacturing
- Distribution
- Healthcare services
- Higher-ed administration
- Public sector
- Financial services operations

### Entry Points

| Entry Point | Pain | Time to Value |
|-------------|------|---------------|
| Shared mailboxes (support@, AR@, vendor@) | Clear SLA pain | Fastest |
| Cross-functional approvals (legal, compliance) | Audit pain | Medium |
| Sales ops/RevOps | Lead response and hygiene pain | Medium |
| Executive support | High-volume inbox management | Fast |

### Land & Expand

1. **Land**: Start with one instrumentation pack (e.g., "Lead Response & Escalations")
2. **Prove**: Demonstrate cycle-time/SLA wins in 30-60 days
3. **Expand**: Adjacent processes and departments

---

## Measuring Impact

### Executive KPIs

| Metric | What It Measures |
|--------|------------------|
| SLA Attainment | % of items meeting SLA by process/queue/region |
| Time-to-First-Response | p50/p90 response times |
| Cycle Time | End-to-end process duration |
| Aging & Backlog | Items >SLA, by owner/process |
| Exception Rate | Rework, bounced ownership, missing approvals |
| Coverage | % of critical processes instrumented |
| Outcome Bridges | Process metrics tied to business KPIs |

### The Leverage

McKinsey's finding: Knowledge workers spend ~28% of their week in email.

This underscores the leverage of instrumenting the inbox. Small efficiency gains compound into measurable business outcomes.

---

## Roadmap

### Phase 0: Pilot (Current)

**Design Partners**: 8VC and select partners

**Capabilities:**
- Switchboard for executive support (web + mobile)
- Playbook configuration (routes, topics, people, SLAs)
- Leadership reports
- Confidence scoring and human-in-the-loop
- Basic audit trail
- SSO, least-privilege connectors

### Phase 1: Scale

**Multi-team deployments**

**Capabilities:**
- Admin console with SLA templates
- Exception playbooks
- BI exports
- Native connectors (Salesforce, NetSuite, Workday, Zendesk, Jira, ServiceNow)
- Outlook/Gmail add-ins for power users
- Texting agent for executive preferences

### Phase 2: Beyond Email

**"Close-the-loop" automation**

**Capabilities:**
- Agents acting against APIs to complete tasks, not just track them
- Cross-company workflows (vendors/customers) with scoped sharing and lineage
- Workflow builder for custom processes
- Advanced analytics and ML-driven insights

---

## Summary

Thorin makes organizations run with accountability and precision.

It turns the email threads where real work already happens into structured, automated workflows with clear owners, SLAs, and measurable outcomes—without asking employees to learn a new app.

This gives leaders:
- **Real-time visibility** into execution and results
- **Focus** by surfacing processes, teams, and colleagues that matter most
- **Accountability** through audit trails and SLA enforcement

The result: **A business that performs better end-to-end, and leaders who can focus their attention where it creates the greatest impact.**

---

## Appendix: Product Suite

| Product | Description | Users |
|---------|-------------|-------|
| **Switchboard** | Process operator tool for triage, routing, tracking | EAs, Ops Managers, Process Owners |
| **Reports** | Leadership dashboards and analytics | Executives, Managers, Ops Leads |
| **Texting Agent** | Natural language configuration via text | Executives |
| **Playbook** | Configuration layer (routes, topics, people, SLAs) | Process Operators, Admins |
| **Workflows** | Multi-stage process definitions | Admins, Process Owners |
| **Integrations** | Connectors to CRM, ERP, ATS, ITSM | IT, Admins |

