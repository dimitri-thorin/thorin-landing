# Thorin Mobile App — Product Requirements Document

**Product:** Thorin Mobile (Switchboard)  
**Version:** 2.0  
**Last Updated:** December 31, 2024  
**Author:** Dimitri Knight  
**Status:** For CEO/CPO Review

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Context & Background](#context--background)
3. [Goals & Success Metrics](#goals--success-metrics)
4. [User Personas](#user-personas)
5. [Feature Overview (P1 vs P2)](#feature-overview-p1-vs-p2)
6. [Navigation & Information Architecture](#navigation--information-architecture)
7. [Core Features](#core-features)
8. [AI Behavior](#ai-behavior)
9. [Notifications](#notifications)
10. [Security & Compliance](#security--compliance)
11. [Accessibility](#accessibility)
12. [Analytics & Instrumentation](#analytics--instrumentation)
13. [Design System](#design-system)
14. [Technical Constraints](#technical-constraints)
15. [Open Questions for Engineering](#open-questions-for-engineering)
16. [Future Vision](#future-vision)
 
---

## Executive Summary

The Thorin Mobile App is the iOS interface for Switchboard—the process operator tool within the Thorin platform. It enables Executive Assistants (EAs) and Chiefs of Staff (CoS) to triage, route, and track email-based work from their mobile devices.

### Why Mobile?

EAs and CoS are expected to maintain a **10-minute SLA** on email processing. They can't always be at their desks. Mobile enables:
- Urgent after-hours triage
- On-the-go monitoring while traveling with executives
- Quick interventions when workflows stall

### Core Experience

A **Tinder-style swipe interface** optimized for fast decision-making:
- **Swipe right**: Accept AI suggestion
- **Swipe left**: Send to executive inbox (with optional note)
- **Tap**: Open detail sheet for full context and manual adjustment

### Design Partner

Joe Lonsdale (8VC) and his EA team, managing ~13,000 emails/month with a 10-minute SLA.

---

## Context & Background

### Thorin Platform

Thorin is an email-native operations layer that delivers automation, reporting, and accountability for teams and enterprises. See [THORIN_VALUE.md](./THORIN_VALUE.md) for full platform vision.

### Switchboard

Switchboard is the process operator tool within Thorin. It enables humans to triage, route, and track email-based workflows. See [SWITCHBOARD_VISION.md](./SWITCHBOARD_VISION.md) for full product vision.

### Mobile App Role

The mobile app is one surface of Switchboard, optimized for:
- Fast triage (swipe-based)
- On-the-go monitoring
- Quick interventions

Full configuration and complex operations remain web-first, with mobile providing visibility and essential actions.

---

## Goals & Success Metrics

### Primary Goals

1. **Enable SLA compliance from anywhere** — EAs meet 10-minute SLA without desktop access
2. **Reduce executive burden** — Fewer unnecessary escalations
3. **Build AI trust over time** — High acceptance rate indicates model improvement

### Success Metrics

#### EA/Operations Metrics

| Metric | Target | Why It Matters |
|--------|--------|----------------|
| SLA compliance rate | >95% | Core operational promise |
| AI suggestion acceptance rate | >80% (after 90 days) | AI quality & trust |
| Time saved per EA (hrs/week) | Measurable reduction | ROI justification |
| Escalation rate to executive | <15% | EA effectiveness |
| Auto-routing coverage | Growing % over time | System learning |

#### Executive Metrics

| Metric | Target | Why It Matters |
|--------|--------|----------------|
| Time to inbox zero | Reduced | Executive productivity |
| Missed important emails | Zero | Trust in system |
| Digest usefulness rating | High | Value of summaries |

#### System Metrics

| Metric | Target | Why It Matters |
|--------|--------|----------------|
| AI confidence accuracy | >90% correlation | Confidence is meaningful |
| Draft request cycle time | Reduced | Workflow efficiency |
| Workflow completion rate | >95% | Processes complete |

---

## User Personas

### Primary: Executive Assistant (EA)

**Role:** Screens and routes incoming email for one or more executives  
**Context:** Works primarily on desktop but needs mobile access when away  
**Goals:** Clear queue efficiently, make accurate routing decisions, meet SLA  
**Mobile Usage:** Quick triage, monitoring tracked items, occasional Playbook reference

### Primary: Chief of Staff (CoS)

**Role:** Senior EA with additional responsibilities for drafting and team management  
**Context:** Often traveling with executive, needs real-time access  
**Goals:** Same as EA, plus draft coordination and workflow oversight  
**Mobile Usage:** Same as EA, plus draft request initiation and workflow monitoring

### Secondary: EA Lead / Admin EA

**Role:** Manages EA team, configures routing rules  
**Context:** Uses web primarily, mobile for monitoring  
**Goals:** Monitor team performance, approve rule changes  
**Mobile Usage:** Reports dashboard, team performance, approval queue

### Tertiary: Executive

**Role:** The principal whose inbox is managed  
**Context:** Stays in Gmail, rarely uses Thorin directly  
**Goals:** Trust that important emails reach them  
**Mobile Usage:** Minimal—primarily receives digests and drafts via Gmail/text

---

## Feature Overview (P1 vs P2)

### P1 — Mobile Launch Requirements

| Feature | Description |
|---------|-------------|
| **Queue (Triage)** | Swipeable card interface for screening/routing |
| **Tracked Items** | Unified view of handoffs + workflow progress |
| **Playbook** | Routes, Topics, People, SLAs, Memories |
| **Reports** | Dashboard with drill-down, role-based views |
| **Settings** | Profile, notifications, admin features |
| **Swipe Actions** | Right = accept AI, Left = send to inbox |
| **Detail Sheet** | Full thread, attachments, routing options |
| **Sender Enrichment** | VIP status, topics, relationship notes via contact card |
| **Screening Actions** | Allow once, Allow always, Private, Block |
| **Routing Actions** | Select from routes, multi-route support |
| **Notes** | AI-generated + EA-editable, voice input |
| **Draft Requests** | Route to drafter, template selection |
| **Time-bound Topics** | Create topics with expiration and alerts |
| **Workflow View** | See stage progress, nudge, escalate |
| **Undo (30s window)** | Gmail-style undo for all actions |
| **OAuth (Google)** | Authentication via Google Workspace |
| **Biometric Auth** | Face ID / Touch ID |
| **Haptic Feedback** | Deliberate haptics for all actions |
| **Sound Design** | Optional audio feedback |
| **Dark Mode** | Full dark mode support |
| **Widgets** | Home screen + lock screen queue count |
| **Live Activity** | SLA countdown for at-risk items |
| **Audit Logs** | View logs (role-based access) |
| **Auto-routing Toggle** | Enable/disable per route |

### P2 — Fast Follow

| Feature | Description |
|---------|-------------|
| **iPad Support** | Adaptive layout for iPad |
| **Action/Clarification Digest** | Full edit capability (web is P1) |
| **Texting Agent Automations** | View automations created via text |
| **Full Workflow Management** | Create/edit stages, checklists |
| **Calendar Integration** | Show availability for scheduling emails |
| **Advanced Filters** | Filter by AI confidence, attachment type |

---

## Navigation & Information Architecture

### Tab Bar (5 Tabs)

| Tab | Icon | Description |
|-----|------|-------------|
| **Queue** | Tray icon | Triage cards, SLA-sorted |
| **Tracked Items** | Paperplane icon | Handoffs + workflows with status |
| **Playbook** | Book icon | Routes, Topics, People, SLAs, Memories |
| **Reports** | Chart icon | Dashboards, drill-down, role-based |
| **Settings** | Gear icon | Profile, notifications, admin |

### Top Bar (Global)

- **Executive Picker**: Switch between executives or "All Inboxes"
- **Queue Count**: Badge per executive

### Playbook Sub-Navigation

```
Playbook
├── Routes (destinations, processes, workflows)
├── Topics (time-bound rules with alerts)
├── People (Person Graph, VIP, sender lists)
├── SLAs (defaults, overrides)
└── Memories (AI learnings, unified + inline)
```

### Settings Structure

```
Settings
├── Profile (name, email, photo, logout)
├── Notifications
│   ├── New items (toggle)
│   ├── SLA risk alerts (toggle)
│   ├── Downstream events (toggle)
│   ├── Auto-routing notifications (toggle)
│   ├── Sound (toggle)
│   └── Channels (push, Slack, text)
├── Security
│   ├── Face ID / Touch ID
│   └── Auto-lock timing
├── On-Call Status (per-executive toggles)
├── Private List (view/edit private senders)
├── My Stats (link to Reports > My Stats)
├── Audit Logs (role-based view)
├── Admin (EA Leads only)
│   ├── Team members
│   ├── Onboard/Offboard EA
│   └── Org-level lists
└── About (version, help, terms)
```

---

## Core Features

### 1. Queue (Triage)

The primary interface for processing incoming email.

#### Card Design

| Element | Description |
|---------|-------------|
| Sender avatar/logo | Visual identifier |
| Sender name + email | Tap to open Person Graph |
| VIP indicator | If sender is VIP |
| Subject line | Full subject |
| Email body | Scrollable, highlighted message with blue line |
| Thread indicator | "1 of 3" if multi-message |
| Attachment indicator | Paper clip + count |
| AI suggestion | Suggested action with route(s) |
| AI reasoning | One-line explanation |
| Confidence badge | High (green), Medium (amber), Low (red) |
| Rule link | "Based on this rule" — tappable |
| Viewing indicator | If another EA has item open |

#### Swipe Behavior

| Gesture | Action | Haptic |
|---------|--------|--------|
| Swipe right (high/medium confidence) | Accept AI suggestion | Success |
| Swipe right (low confidence) | Blocked, bounces back | Warning |
| Swipe left | Opens note prompt → Send to inbox | Medium |
| Tap | Open detail sheet | Light |
| Vertical scroll | Read email body | None |

#### Queue Sorting

Items sorted by **SLA risk** (most urgent first).

Filter options:
- By executive
- All inboxes

### 2. Detail Sheet

iOS-native bottom sheet for full context and manual adjustment.

#### Sections

| Section | Content |
|---------|---------|
| **Header** | Sender info (tappable for Person Graph), close button |
| **Thread View** | All messages, highlighted message marked with blue line |
| **Attachments** | Auto-expanded for attachment-heavy emails, Quick Look preview |
| **Screening Options** | Tappable tiles: Allow once, Allow always, Private, Block |
| **Routing Options** | Tappable tiles from Playbook routes (multi-select) |
| **Note** | AI-generated (editable) + voice input button |
| **Actions** | "Confirm" button, secondary options |

#### Screening Actions

| Action | Meaning |
|--------|---------|
| **Allow once** | Process this email, sender remains unknown |
| **Allow always** | Whitelist sender for future emails |
| **Private** | Sender's emails bypass Switchboard (requires confirmation + exec notification) |
| **Block** | Blacklist sender, auto-block future emails |

#### Routing

- Routes displayed as tappable tiles
- Multiple routes can be selected
- AI pre-selects recommended route(s)
- "Route for Draft" option when applicable

### 3. Sender Enrichment (Person Graph)

Tap sender name/avatar to open **Sender Profile Sheet**.

#### Visible Context

- Name, email, organization
- AI-inferred context ("8VC portfolio company, autonomous vessels")
- VIP status (internal and external)
- Interaction history ("47 emails, last: 3 days ago")
- Associated topics
- Associated processes
- Relationship notes

#### Editable Fields

- VIP status toggle
- Associated topics (multi-select)
- Associated processes (multi-select)
- Relationship notes (free text)

#### Audit

All edits logged with who/when/what.

### 4. Tracked Items

Unified view of everything that's been actioned.

#### Two Types

| Type | Description |
|------|-------------|
| **Handoffs** | Single-step routing, tracked for recipient action |
| **Workflows** | Multi-stage processes with stage progression |

#### List View

| Column | Content |
|--------|---------|
| Sender/Subject | From original email |
| Route/Process | Where it was sent |
| Status | Pending, Opened, In Progress, Draft Pending, Complete, SLA Breach |
| Time | Since routed |
| Owner | Current owner (for workflows: current stage owner) |

#### Filter Options

- Handoffs vs Workflows
- By executive
- By status
- By route/process

#### Item Detail

- Full original email
- Routing history
- For workflows: Stage progress, checklist items, time per stage
- Actions: Nudge owner, Add note, Escalate, Re-route

### 5. Playbook

Centralized configuration for how Switchboard behaves.

#### Routes Section

**List View:**
- Route name
- Description
- Destinations (people, aliases)
- Type indicator (handoff destination vs workflow)
- Pending approval badge (if applicable)

**Detail View:**
- Overview tab: Full description, inclusion/exclusion criteria
- Performance tab: Accuracy, volume, response times
- Memory tab: AI learnings for this route

**Actions:**
- Add new route (requires executive approval)
- Edit route (requires approval for changes)
- Toggle auto-routing (if accuracy threshold met)

#### Topics Section

**List View:**
- Topic name
- Priority/SLA effect
- Expiration date (if time-bound)
- Alert configuration

**Detail View:**
- Definition (keywords, patterns, natural language)
- Priority effect
- SLA override
- Routing effect (if any)
- Alert recipients and channels
- Confidentiality settings

**Actions:**
- Create topic (with optional expiration)
- Edit topic
- Configure alerts

#### People Section

**List View:**
- Contact name, email
- VIP status badge
- List type (whitelist, blacklist, private, unknown)
- Interaction count

**Detail View:**
- Full Person Graph (same as Sender Profile Sheet)
- Interaction history timeline
- Associated topics and processes

**Search/Filter:**
- By name/email
- By list type
- By VIP status

#### SLAs Section

**Hierarchy Display:**
- System default
- Per-process overrides
- Per-topic overrides
- Per-sender overrides

**Key Principle:** Shortest SLA wins when multiple apply.

**Warnings:** Alert when creating aggressive SLAs on broad topics.

#### Memories Section

**Unified View:**
- All AI learnings across routes, topics, people, digests
- Filterable by type
- Searchable
- Chronological or by confidence

**Memory Detail:**
- What was learned
- Source email/interaction
- AI suggestion vs chosen action
- Date learned

**Also appears inline** in Routes, Topics, People sections for context.

### 6. Reports

Leadership dashboards with drill-down capability.

#### Executive View

- Overall SLA compliance
- Time saved by Switchboard
- Items at risk (tappable for drill-down)
- Team performance summary
- Outcome metrics (if configured)

#### EA Lead View

- Team member performance table
- SLA compliance by EA
- AI acceptance rate by EA
- Escalation rate by EA
- Coverage metrics

#### Individual EA View

Accessible via Settings > My Stats or Reports tab:
- Items processed (today, week, month)
- Average response time
- SLA compliance rate
- AI acceptance rate
- Escalation rate

#### Report Types

- Real-time dashboard
- Daily snapshot
- Weekly snapshot
- Drill-down to individual items

### 7. Draft Requests

Streamlined workflow for requesting and receiving drafts.

#### Creating a Draft Request

1. EA routes email to appropriate drafter (Policy CoS, Deals CoS, etc.)
2. Selects "Draft Request" intent
3. Optionally selects template (for process drafts) or adds note
4. Confirms routing

#### Draft Completion Flow

1. Drafter writes draft in Gmail (reply to forwarded thread)
2. Thorin detects draft via AI inference
3. If low confidence: EA reviews in Switchboard to confirm attribution
4. Draft lands in executive's Gmail Drafts folder
5. Executive reviews, edits, sends
6. EA and Executive notified (push, text)

#### Attribution (Low Confidence Fallback)

If AI can't confidently match draft to request:
1. Draft appears in Switchboard as "Draft received - needs attribution"
2. EA reviews and confirms "This is the draft for [original email]"
3. EA clicks "Send to [Executive]'s drafts"

### 8. Undo

Gmail-style undo window for all actions.

- **Duration**: 30 seconds
- **Display**: Toast at bottom: "[Action taken] — Undo"
- **Behavior**: Action is held for 30s, then committed
- **App termination**: Action commits immediately (undo is UI sugar)

### 9. Widgets & Live Activity

#### Home Screen Widget

**Small:** Total queue count  
**Medium:** Queue count by executive

#### Lock Screen Widget

Queue count, quick glance without unlocking.

#### Live Activity

When items approach SLA breach:
- Persistent banner on lock screen
- Shows: "[X] items nearing SLA — [time] remaining"
- Tappable to open app

---

## AI Behavior

### Confidence Levels

| Level | Threshold | UI | Behavior |
|-------|-----------|-------|----------|
| High | >85% | Green badge | Swipe-right enabled |
| Medium | 60-85% | Amber badge | Swipe-right enabled, reasoning prominent |
| Low | <60% | Red badge | Swipe-right blocked, must tap to review |

### Confidence Factors

- AI model certainty on classification
- Number of similar examples in memories
- Sender familiarity (known vs unknown)
- Topic clarity and match strength

### AI Suggestions

Every item includes:
- Screening action (for unknown senders)
- Suggested route(s)
- Reasoning (one-line explanation)
- Confidence level
- Rule attribution (if applicable)
- AI-generated note (for executive context)

### Auto-Routing

When a route achieves high accuracy:
- EA can enable auto-routing in Playbook
- Items matching that route are handled automatically
- Logged in Tracked Items
- EA receives notification (can be disabled)
- **Threshold**: Must be significantly more accurate than human (self-driving car standard)

### Learning Loop

| Input | Effect |
|-------|--------|
| EA accepts suggestion | Positive signal |
| EA modifies suggestion | Implicit correction |
| EA marks "This was wrong" | Explicit correction with optional reasoning |
| EA edits digest | Digest generation improves |
| Executive action on escalated item | AI learns from executive's handling |

### Rule Changes

- EAs can propose new routes, topics, rules
- Changes require executive or admin EA approval
- Approved changes become active immediately
- Memories capture the change and reasoning

---

## Notifications

### Triggers

| Event | Recipients | Content |
|-------|------------|---------|
| New item in queue | On-call EA | "New from [Sender]: [Subject]" |
| Item approaching SLA | On-call EA | "[Exec]: X items nearing SLA" |
| SLA breach | On-call EA | "[Exec]: Item overdue — [Subject]" |
| Draft completed | Requesting EA + Executive (text) | "Draft ready: [Subject]" |
| Draft needs attribution | Requesting EA | "Draft received — confirm attribution" |
| Workflow stage change | Initiating EA | "[Item] moved to [Stage]" |
| Tracked item stuck | Initiating EA | "[Item] at risk — [Recipient] hasn't acted" |
| Auto-routing decision | On-call EA (optional) | "Auto-routed: [Subject] → [Route]" |
| Topic alert | Configured recipients | "[Topic] mentioned: [Subject]" |
| Rule/automation needs approval | Executive, Admin EA | "Approval needed: [Rule name]" |

### Channels

- Push notification (default)
- Slack (configurable)
- Text/SMS (configurable)
- Email (for digests)

### Configuration

All notifications configurable in Settings:
- Per-event-type toggles
- Channel preferences
- Sound on/off

---

## Security & Compliance

### Requirements

- **SOC 2 Type II** compliance (roadmap)
- **Enterprise-grade** security posture
- Data handling appropriate for executive communications

### Authentication

| Method | Usage |
|--------|-------|
| Google OAuth | Primary authentication via Google Workspace |
| Face ID / Touch ID | Biometric unlock for returning users |
| Session duration | ~2 weeks (configurable), re-auth on sensitive actions |

### Data Protection

| Concern | Approach |
|---------|----------|
| Data at rest | iOS keychain for tokens, encrypted container for cached data |
| Data in transit | TLS 1.3, certificate pinning |
| Attachment handling | Stream without local storage |
| Cache expiration | Purge cached emails after 24 hours |
| Jailbreak detection | Implemented for enterprise compliance |

### Permissions Requested

| Permission | Reason | Required |
|------------|--------|----------|
| Push Notifications | SLA alerts, new items | Yes |
| Face ID / Touch ID | Secure unlock | Yes |
| Microphone | Voice-to-text for notes | Yes |
| Contacts | Enrich Person Graph | Yes |
| Calendar | Context for scheduling emails | Yes |
| Background App Refresh | Keep queue updated | Recommended |

### Audit Logs

- **Scope**: Every screening decision, routing action, Playbook edit, auto-routing decision, AI suggestion
- **Access**: Role-based (admins see all, others see permissioned)
- **Retention**: Permanent (configurable)
- **Export**: SIEM integration available
- **Mobile**: Viewable in Settings > Audit Logs

### Confidentiality

- Topics can have confidentiality settings
- Same topic, different visibility by role
- Inherited from organizational access policies
- Sensitive topics require executive approval

---

## Accessibility

### Apple Accessibility Compliance

| Feature | Implementation |
|---------|----------------|
| VoiceOver | Full support, meaningful labels for all elements |
| Dynamic Type | All text sizes supported |
| Reduce Motion | Alternative animations for swipe actions |
| Color contrast | WCAG AA minimum |
| Haptics | Supplement visual, not replace |
| Touch targets | Minimum 44x44pt |

### Swipe Alternative

For users who cannot swipe:
- "Accept" and "Send to Inbox" buttons visible at card bottom
- Accessible via VoiceOver custom actions

---

## Analytics & Instrumentation

### Platform

**Hex** for data analytics (existing company tool)

### Events

| Event | Properties |
|-------|------------|
| `app_opened` | source (notification, widget, direct) |
| `card_viewed` | item_id, executive_id, time_in_queue, confidence |
| `card_swiped_right` | item_id, ai_accepted, modifications |
| `card_swiped_left` | item_id, note_added, note_source (voice, typed, suggestion) |
| `detail_sheet_opened` | item_id, trigger (tap, low_confidence) |
| `action_confirmed` | item_id, action_type, routes_selected, note_length |
| `action_undone` | item_id, action_type, time_to_undo |
| `sender_enriched` | sender_id, fields_modified |
| `route_viewed` | route_id, tab (overview, performance, memory) |
| `route_created` | route_id |
| `topic_created` | topic_id, has_expiration, has_alerts |
| `auto_routing_toggled` | route_id, enabled |
| `feedback_submitted` | item_id, feedback_type |
| `voice_note_used` | item_id |
| `executive_switched` | from_exec, to_exec |
| `workflow_nudged` | workflow_id, stage |
| `draft_request_created` | item_id, drafter, template_used |

---

## Design System

### Foundation

Based on **IBM Carbon Design System** adapted for iOS, using **Radix UI colors**.

### Typography

- **Typeface**: Inter (system font fallback: SF Pro)
- **Sizes**: Follow iOS Human Interface Guidelines

### Colors (Radix UI)

| Semantic | Color | Usage |
|----------|-------|-------|
| Neutral | Gray | Backgrounds, text, borders |
| Accent | Blue | Primary actions, links |
| Constructive | Grass | Success, high confidence |
| Warning | Amber | Medium confidence, SLA risk |
| Destructive | Tomato | Errors, low confidence, SLA breach |

### Dark Mode

Full support from launch, respects iOS system setting.

### Haptic Patterns

| Action | Pattern |
|--------|---------|
| Swipe right (accept) | Success (light tap) |
| Swipe left (send to inbox) | Medium impact |
| Low-confidence blocked | Warning (error pattern) |
| Undo tap | Light impact |
| Card tap | Light impact |

### Sound Design

Optional audio feedback (disabled by default):
- `swipe_right.wav` — Confirmation sound
- `swipe_left.wav` — Send sound
- `undo.wav` — Reversal sound

---

## Technical Constraints

### Platform Requirements

- **iOS 17.0+** minimum
- **iPhone** only for v1 (iPad is P2)
- **Swift 5.9+**
- **SwiftUI** (UIKit where necessary)

### Connectivity

- **No offline support** — App requires connectivity
- Clear "No connection" state
- Aggressive refresh on foreground

### Performance Targets

| Metric | Target |
|--------|--------|
| App launch (cold) | <2 seconds |
| Card transition | <100ms |
| Detail sheet open | <200ms |
| Network request timeout | 30 seconds |
| Queue refresh | <1 second |

---

## Open Questions for Engineering

1. **API Format**: REST vs GraphQL?
2. **Real-time Updates**: WebSocket vs SSE vs polling for queue and claim/lock?
3. **Auth Token Management**: Reuse web OAuth flow?
4. **Draft Detection**: How does Thorin detect draft completion in Gmail threads?
5. **Gmail Drafts API**: Creating drafts in executive's Gmail account
6. **Push Infrastructure**: APNs directly or via service?
7. **Claim/Lock Protocol**: Exact mechanism and timeout?

---

## Future Vision

### Process Operator Expansion

The mobile app is designed to generalize beyond EA/Executive support:
- **Vendor Onboarding Switchboard**: Ops managers triage vendor requests
- **Legal Intake Switchboard**: Legal ops manage incoming requests
- **Collections Switchboard**: AR managers track payment follow-ups

Same app, different Playbook configuration.

### Texting Agent Integration

Executives configure preferences via natural language text:
- "Archive all newsletters and send me a weekly summary"
- "Treat emails from Sequoia as high priority for the next week"

Mobile app will display automations created via text, allowing EAs to view and suggest modifications.

### Advanced Workflows

Full workflow creation and management from mobile:
- Define stages and checklists
- Set per-stage SLAs and owners
- Create workflow templates

### Cross-Company Workflows

Workflows that span organizations:
- Vendor ←→ Company
- Customer ←→ Support
- LP ←→ Fund

Scoped sharing and lineage tracking.

---

## Appendix A: User Flows

### Flow 1: Triage Unknown Sender (High Confidence)

```
1. EA opens app → Queue tab
2. Card shows: Unknown sender, subject, body, AI suggestion (Allow once, route to Deals)
3. Confidence: High (green)
4. EA swipes right
5. Success haptic, card animates right
6. Undo toast: "Routed to Deals — Undo" (30s)
7. Next card appears
```

### Flow 2: Triage Unknown Sender (Low Confidence)

```
1. Card shows: Unknown sender, AI suggestion
2. Confidence: Low (red)
3. EA attempts swipe right → Blocked, card bounces, warning haptic
4. EA taps card → Detail sheet opens
5. EA reads thread, reviews AI reasoning
6. EA selects screening action (Allow always)
7. EA optionally enriches sender (tap avatar → add VIP, topics)
8. EA selects route(s)
9. EA taps Confirm
10. Sheet dismisses, next card appears
```

### Flow 3: Send to Executive Inbox

```
1. Card shows item EA is unsure about
2. EA swipes left
3. Note prompt appears with:
   - AI-generated note (editable)
   - Suggested reasons ("Need exec relationship context")
   - Voice input button
4. EA edits note or records voice
5. EA taps "Send to Inbox"
6. Item goes to executive
7. Undo toast appears
8. AI will learn from executive's action
```

### Flow 4: Create Draft Request

```
1. EA in detail sheet for email requiring response
2. EA taps "Request Draft"
3. Selects drafter (Policy CoS)
4. Adds note: "Please draft a polite decline"
5. Optionally selects template
6. Taps Confirm
7. Request routed to drafter
8. Tracked in Tracked Items as "Draft Pending"
9. When complete: notification to EA + draft in exec's Gmail
```

### Flow 5: Monitor Workflow

```
1. EA opens Tracked Items tab
2. Filters to Workflows
3. Sees: "Vendor Onboarding - Acme Corp" - Stage 2 of 4
4. Taps item
5. Detail shows: Stage history, current owner, checklist progress
6. Item is stuck (SLA breach indicator)
7. EA taps "Nudge" → Owner receives notification
8. EA adds note: "Client is asking for update"
```

### Flow 6: Create Time-Bound Topic

```
1. EA opens Playbook > Topics
2. Taps "+" to create
3. Enters:
   - Name: "Series B Close"
   - Definition: "Emails about NeuralTech Series B"
   - Priority: High
   - SLA: 5 minutes
   - Expiration: 2 weeks
   - Alerts: Push to Joe, Slack to #deals
4. Taps Save
5. Topic active immediately (or pending approval if configured)
```

---

## Appendix B: Terminology

| Term | Definition |
|------|------------|
| **Switchboard** | The process operator tool within Thorin |
| **Queue** | Incoming items awaiting triage |
| **Tracked Items** | Handoffs and workflows that have been actioned |
| **Playbook** | All configuration (routes, topics, people, SLAs, memories) |
| **Route** | A destination for email |
| **Workflow** | A multi-stage process with defined stages and owners |
| **Handoff** | A single-step routing to a destination |
| **Topic** | A rule affecting priority, SLA, routing, or alerts |
| **Person Graph** | The database of sender/contact relationships |
| **Memory** | An AI learning from a human correction |
| **Confidence** | AI's certainty level (High, Medium, Low) |
| **Send to Inbox** | Escalate to executive with note |
| **Auto-routing** | AI handles items automatically when accuracy is high |

---

## Appendix C: Changes from Previous PRD

| Area | Previous | Updated |
|------|----------|---------|
| Navigation | 4 tabs | 5 tabs (+ Reports) |
| "Routebook" | Routes only | "Playbook" with Routes, Topics, People, SLAs, Memories |
| "Routed" | Simple list | "Tracked Items" with handoffs + workflows |
| Person Graph | Whitelist/blacklist/private | Rich model: VIP, topics, history, notes, audit |
| Topics | Not included | Time-bound rules with expiration and alerts |
| Workflows | Not included | View + nudge/escalate (full management P2) |
| SLAs | 10-min fixed | Layered (sender > topic > process > default), shortest wins |
| Memories | Per-route | Unified view + inline in sections |
| Draft Requests | Simple route | Full flow with detection, attribution, Gmail draft creation |
| Digest | Not detailed | Performance + Action/Clarification types |
| Reports | EA stats only | Full dashboard with drill-down, role-based views |
| Audit | Basic | Comprehensive, role-based, permanent, mobile viewable |
| Auto-routing | Not detailed | Toggle with high accuracy threshold |
| Notifications | Basic | Multi-channel (push, Slack, text), per-event config |
| Future Vision | iPad only | Process operators, texting agent, cross-company workflows |

