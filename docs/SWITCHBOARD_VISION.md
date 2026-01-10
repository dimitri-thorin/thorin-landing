# Switchboard Product Vision

**Product:** Switchboard  
**Part of:** Thorin Product Suite  
**Version:** 1.0  
**Last Updated:** December 31, 2024  
**Status:** For CEO/CPO Review

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Product Definition](#product-definition)
3. [Primary Use Case: Executive Support](#primary-use-case-executive-support)
4. [The Process Operator Abstraction](#the-process-operator-abstraction)
5. [Core Capabilities](#core-capabilities)
6. [AI Philosophy](#ai-philosophy)
7. [User Experience Principles](#user-experience-principles)
8. [Success Metrics](#success-metrics)
9. [Risks & Mitigations](#risks--mitigations)
10. [Future Vision](#future-vision)

---

## Executive Summary

Switchboard is the process operator's command center within the Thorin platform. It enables individuals responsible for managing email-based workflows to triage, route, and track communications with precision, accountability, and AI assistance.

The first instantiation of Switchboard serves **Executive Assistants (EAs) and Chiefs of Staff** who manage high-volume executive inboxes. These process operators screen incoming email, route messages to the right destinations, track workflow completion, and ensure SLA compliance—all while maintaining the executive's trust that nothing important slips through.

Switchboard embodies Thorin's core thesis: **email is an operational system of record**, and the people who manage email workflows deserve tools that match the sophistication of their work.

---

## Product Definition

### What Switchboard Is

Switchboard is an **email operations tool for process operators**—the people responsible for ensuring that email-based work gets to the right place, handled by the right people, within the right timeframe.

A process operator using Switchboard can:
- **Triage** incoming emails (screen unknown senders, route to destinations)
- **Track** handoffs and multi-stage workflows
- **Configure** routing rules, topics, SLAs, and sender relationships
- **Monitor** SLA compliance and workflow health
- **Learn** from AI suggestions while teaching the AI through corrections

### What Switchboard Is Not

- **Not a personal productivity tool**: We don't optimize inbox zero or email drafting for individuals
- **Not a support ticketing system**: We're not competing with Zendesk or Front for customer support
- **Not a CRM**: We don't replace Salesforce, but we instrument the work that happens before data enters a CRM

### Design Partner

**Joe Lonsdale** (Founder of Palantir, 8VC, Cicero Institute) serves as our design partner. His EA team manages ~13,000 emails per month with a 10-minute SLA expectation. Switchboard is designed to meet the demands of this high-volume, high-stakes environment.

---

## Primary Use Case: Executive Support

### The Problem

Executive Assistants and Chiefs of Staff are highly skilled professionals performing critical work with inadequate tools. They:

- Screen hundreds of emails daily, deciding what deserves executive attention
- Route messages to the right teams (deals, legal, scheduling, portfolio support)
- Track requests to ensure follow-through
- Maintain relationships on behalf of the executive
- Draft responses and coordinate workflows across stakeholders

Yet they do this work inside Gmail—a tool designed for personal email, not operational process management. There's no SLA tracking, no workflow visibility, no AI assistance, and no audit trail.

### The Solution

Switchboard gives EAs and CoS:

| Capability | What It Means |
|------------|---------------|
| **Intelligent Triage** | AI suggests routing with reasoning; EA confirms or adjusts |
| **Workflow Tracking** | See where every request stands, who owns it, and whether it's at risk |
| **Playbook Configuration** | Define routes, topics, sender rules, and SLAs in one place |
| **Leadership Reports** | Dashboards showing SLA compliance, throughput, and bottlenecks |
| **Mobile Access** | Triage on the go with a fast, swipe-based interface |

### The Outcome

- **For the Executive**: Confidence that important emails are handled, noise is filtered, and nothing falls through
- **For the EA/CoS**: Professional tools that match the sophistication of their work, with AI assistance that learns over time
- **For the Organization**: Accountability, visibility, and measurable performance for email-based operations

---

## The Process Operator Abstraction

While Switchboard launches with Executive Support, the underlying abstraction is generalizable.

### What Is a Process Operator?

A **process operator** is anyone responsible for managing an email-based business process:

| Domain | Process Operator | The "Inbox" They Manage |
|--------|------------------|------------------------|
| Executive Support | EA, Chief of Staff | joe@8vc.com |
| Vendor Onboarding | Ops Manager | vendors@company.com |
| Legal Intake | Legal Ops | legal@company.com |
| Collections | AR Manager | ar@company.com |
| Recruiting | Recruiting Coordinator | recruiting@company.com |
| Customer Escalations | Support Lead | escalations@company.com |

Each process operator has the same fundamental job:
1. **Triage**: What is this email? Does it belong here?
2. **Route**: Where should it go? Who owns it?
3. **Track**: Is it being handled? Is it at risk?
4. **Report**: How is the process performing?

### One Tool, Many Processes

Switchboard is designed so that:
- The **EA managing Joe's inbox** uses the same tool as
- The **Ops Manager managing vendor onboarding**

The difference is configuration (routes, SLAs, workflows), not capability. This unlocks:
- **Enterprise-wide deployment** of process operations tooling
- **Consistent reporting** across all email-based workflows
- **Shared AI learning** that improves classification across domains

---

## Core Capabilities

### 1. Triage (Queue)

The primary interface for processing incoming email.

**For Unknown Senders (Screening):**
- **Allow once**: Process this email, sender remains unknown
- **Allow always**: Whitelist sender for future emails
- **Private**: Sender's emails bypass Switchboard entirely (personal contacts)
- **Block**: Blacklist sender, auto-block future emails

**For Known Senders (Routing):**
- AI suggests destination(s) with reasoning
- EA confirms or adjusts
- Multiple routes supported (multi-destination)

**Mobile UX:**
- Swipe-right: Accept AI suggestion
- Swipe-left: Send to executive inbox (with optional note)
- Tap: Open detail sheet for full thread, attachments, manual adjustment

### 2. Tracked Items (Handoffs + Workflows)

Unified view of everything that's been routed.

**Handoffs:**
- Single-step routing to a person or team
- Tracked for: recipient action, SLA compliance
- "Over the fence" model—Switchboard tracks that it was delivered and acted upon

**Workflows:**
- Multi-stage processes with defined stages, checklists, and owners
- Each stage has assignment logic and SLA
- Switchboard tracks progression through stages
- Examples: Vendor Onboarding, Contract Review, Recruiting Loop

**Mobile Capabilities:**
- View workflow stage and progress
- Nudge current owner
- Escalate stuck items
- Add notes/comments

### 3. Playbook (Configuration)

Centralized configuration for how Switchboard behaves.

**Routes:**
- Destinations (people, aliases, queues)
- Processes (multi-stage workflows)
- Templates (for processes that need standard responses)

**Topics:**
- Time-bound priority themes (e.g., "Series B Close" for 2 weeks)
- Can elevate priority, adjust SLA, trigger alerts, influence routing
- Expiration dates supported
- Configurable alerts (push, Slack, text)

**People (Person Graph):**
- Sender profiles with rich context
- VIP status (internal and external)
- Interaction history and frequency
- Associated topics and processes
- Relationship notes
- Edit audit log

**SLAs:**
- System defaults
- Per-process overrides
- Per-topic overrides
- Per-sender/VIP overrides
- **Shortest SLA wins** when multiple apply
- Warnings for overly aggressive SLAs on broad topics

**Memories:**
- AI learnings from corrections
- Inline within each section (contextual)
- Unified Memories view for audit/search
- Powers AI improvement over time

### 4. Reports (Leadership Visibility)

Dashboards for executives and EA leads.

**Executive View:**
- Overall SLA compliance
- Time saved by Switchboard
- Items at risk (drill-down)
- Team performance summary
- Outcome metrics

**EA Lead View:**
- Team member performance
- SLA compliance by EA
- AI acceptance rate by EA
- Coverage metrics

**Report Types:**
- Real-time dashboards
- Daily/weekly snapshots
- Drill-down to individual items

### 5. Digests

**Performance/Impact Report:**
- Automated stats (emails screened, routed, time saved)
- SLA compliance metrics
- Routing breakdown by destination
- Sent automatically to show Switchboard's value

**Action/Clarification Digest:**
- AI-generated questions and context for executive
- Items needing executive input or decision
- EA reviews and edits before sending
- EA edits become memories for future digest generation
- Triggers: End of day, accumulated threshold, EA manual initiation

### 6. Draft Management

Streamlined workflow for requesting and receiving drafts.

**Flow:**
1. EA routes email to appropriate drafter (Policy CoS, Deals CoS, etc.)
2. Drafter writes in their email client
3. Thorin detects draft completion (AI inference, with Switchboard fallback for low confidence)
4. Draft lands in executive's Gmail drafts folder
5. Executive reviews, edits, sends

**Features:**
- Draft requests routable from mobile
- Template library for processes (not for executive's human-written drafts)
- Attachments transfer to executive's draft
- Notification when draft is ready (push, text)

---

## AI Philosophy

### Human-in-the-Loop

Switchboard AI **never auto-acts without permission**. The philosophy:

1. **AI suggests** with reasoning and confidence level
2. **Human confirms** or adjusts
3. **AI learns** from the decision
4. **Trust builds** over time
5. **Auto-routing unlocked** when accuracy threshold reached

### Confidence Levels

| Level | Meaning | Behavior |
|-------|---------|----------|
| **High** | AI is confident in suggestion | Fast-path enabled (swipe-right) |
| **Medium** | AI has reasonable confidence | Fast-path enabled, reasoning prominent |
| **Low** | AI is uncertain | Must tap to review before acting |

Confidence is determined by:
- AI model certainty
- Number of similar examples in memories
- Sender familiarity
- Topic clarity

### Auto-Routing

When a route/sender achieves consistently high accuracy:
- Process operator can enable auto-routing
- Items are handled automatically, logged in Tracked Items
- Operators receive notifications (can be disabled)
- Easy to disable if issues arise

**The bar is high**: Like self-driving cars, auto-routing must be demonstrably more accurate than human performance—an order of magnitude better—to warrant trust.

### Memories & Learning

Every correction teaches the AI:
- Implicit feedback: EA overrides suggestion
- Explicit feedback: EA indicates "This was wrong" with optional reasoning
- Digest edits: EA modifications to AI-generated digests
- All memories searchable and auditable

---

## User Experience Principles

### 1. No Behavior Tax

Users stay in their natural environment (Gmail) as much as possible. Switchboard's visible surfaces are:
- **Mobile app**: Fast triage on the go
- **Web app**: Full configuration and reporting
- **Email markers**: Labels, inline chips (minimal)

Most email senders and recipients never know Switchboard exists.

### 2. Speed Over Ceremony

The mobile app is designed for **sub-10-second decisions**:
- Swipe gestures for common actions
- AI suggestions pre-selected
- Progressive disclosure (detail on tap)
- Undo window (30 seconds) for safety without friction

### 3. Trust Through Transparency

Every AI decision is explainable:
- Reasoning shown with every suggestion
- Confidence level visible
- Rule attribution ("Based on this rule")
- Full audit trail for accountability

### 4. Progressive Automation

The system gets better over time:
- Start with full human review
- AI learns from every decision
- Accuracy improves, confidence increases
- Auto-routing unlocked at high accuracy
- Humans always in control of the policy

---

## Success Metrics

### EA/Operations Metrics

| Metric | Target | Why It Matters |
|--------|--------|----------------|
| SLA compliance rate | >95% | Core operational promise |
| AI suggestion acceptance rate | >80% (after 90 days) | AI quality & trust |
| Time saved per EA (hrs/week) | Measurable reduction | ROI justification |
| Escalation rate to executive | <15% | EA effectiveness |
| Auto-routing coverage | Growing % over time | System learning |

### Executive Metrics

| Metric | Target | Why It Matters |
|--------|--------|----------------|
| Time to inbox zero | Reduced | Executive productivity |
| Missed important emails | Zero | Trust in system |
| Digest usefulness rating | High | Value of summaries |

### System Metrics

| Metric | Target | Why It Matters |
|--------|--------|----------------|
| AI confidence accuracy | >90% correlation | Confidence is meaningful |
| Draft request cycle time | Reduced | Workflow efficiency |
| Workflow completion rate | >95% | Processes complete |

---

## Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| **AI accuracy concerns** | Human-in-the-loop, confidence scoring, low-confidence requires review, memories improve over time |
| **Over-reliance on auto-routing** | High threshold (95%+), executive approval to enable, easy to disable, notifications default on |
| **EA resistance to new tool** | Mobile-first for on-the-go (requested by EA team), minimal friction swipe UX |
| **Executive trust** | Transparent audit logs, clear AI reasoning, undo capability, draft lands in Gmail drafts |
| **Privacy/security** | SOC 2 compliance, role-based access, confidential topics, enterprise security |
| **Workflow complexity creep** | Simple defaults, progressive disclosure, power features optional |
| **Platform risk (Google/Microsoft)** | Thorin's value is cross-process control + reporting, not just email features |
| **Overly aggressive SLAs** | Warnings when creating broad low-threshold SLAs, approval for sensitive configurations |

---

## Future Vision

### Near-Term: Process Operator Expansion

Switchboard for any email-based business process:
- **Vendor Onboarding Switchboard**: Ops managers triage vendor requests
- **Legal Intake Switchboard**: Legal ops manage incoming requests
- **Collections Switchboard**: AR managers track payment follow-ups
- **Recruiting Switchboard**: Coordinators manage candidate communications

Same tool, different configuration. Unified reporting across all processes.

### Medium-Term: Texting Agent

Executives configure Switchboard via natural language text:
- Joe texts: "Archive all newsletters and send me a weekly summary"
- Agent responds, confirms, creates automation
- Automations visible in web/mobile Playbook
- EA can view and suggest modifications

This extends "no behavior tax" to executives themselves.

### Long-Term: Cross-Company Workflows

Switchboard orchestrates workflows that span organizations:
- Vendor ←→ Company communications
- Customer ←→ Support escalations
- LP ←→ Fund communications

Scoped sharing, lineage tracking, and audit trails across organizational boundaries.

### The End State

Every email-based business process—internal or external—runs through Switchboard. Organizations have complete visibility into email-based work, measurable SLAs, and AI that continuously improves.

Email becomes what it should have been all along: an **operational system of record** with the accountability, automation, and visibility of purpose-built enterprise software—without the behavior tax.

---

## Appendix: Terminology

| Term | Definition |
|------|------------|
| **Switchboard** | The process operator tool within Thorin |
| **Process Operator** | Person responsible for managing an email-based workflow |
| **Queue** | Incoming items awaiting triage |
| **Tracked Items** | Handoffs and workflows that have been actioned |
| **Playbook** | All configuration (routes, topics, people, SLAs, memories) |
| **Route** | A destination for email (person, alias, queue) |
| **Workflow** | A multi-stage process with defined stages and owners |
| **Handoff** | A single-step routing to a destination |
| **Topic** | A time-bound or permanent theme that affects priority, SLA, routing, or alerts |
| **Person Graph** | The database of sender/contact relationships and attributes |
| **Memory** | An AI learning from a human correction |
| **Digest** | A summary email (performance report or action/clarification) |

