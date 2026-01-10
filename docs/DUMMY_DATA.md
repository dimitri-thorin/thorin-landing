# Thorin iOS — Dummy Data Specification

**Purpose:** Realistic sample data for Joe Lonsdale context demo  
**Target:** Hundreds of examples that resonate with Joe and his EA team  
**Version:** 2.0  
**Last Updated:** December 31, 2024

---

## Table of Contents

1. [Overview](#overview)
2. [Executives](#executives)
3. [Users (EAs)](#users-eas)
4. [Routes & Workflows](#routes--workflows)
5. [Topics](#topics)
6. [Senders & Person Graph](#senders--person-graph)
7. [SLA Configurations](#sla-configurations)
8. [Queue Items by Category](#queue-items-by-category)
9. [Tracked Items](#tracked-items)
10. [Memories](#memories)
11. [Draft Requests](#draft-requests)
12. [Audit Log Examples](#audit-log-examples)
13. [Implementation Notes](#implementation-notes)

---

## Overview

This document specifies dummy data that reflects the real-world context of:

- **Joe Lonsdale** — Founder of Palantir, 8VC, Cicero Institute, Addepar
- **8VC** — Venture capital firm focused on technology
- **Portfolio companies** — Saronic, Anduril, Palantir, Scale AI, Ramp, and others
- **Board relationships** — Multiple company boards
- **Media & Policy** — Cicero Institute, public policy work
- **Personal** — Family, personal contacts

The data should feel authentic when demonstrated to Joe and his EAs.

---

## Executives

```swift
let executives = [
    Executive(
        id: UUID(uuidString: "E001-...")!,
        name: "Joe Lonsdale",
        email: "joe@8vc.com",
        avatarURL: nil,
        queueCount: 24
    ),
    Executive(
        id: UUID(uuidString: "E002-...")!,
        name: "Kevin Niechen",
        email: "kevin@8vc.com",
        avatarURL: nil,
        queueCount: 12
    ),
    Executive(
        id: UUID(uuidString: "E003-...")!,
        name: "Drew Oetting",
        email: "drew@8vc.com",
        avatarURL: nil,
        queueCount: 8
    )
]
```

---

## Users (EAs)

```swift
let users = [
    User(
        id: UUID(uuidString: "U001-...")!,
        name: "Sarah Chen",
        email: "sarah@8vc.com",
        avatarURL: nil,
        role: .ea,
        supportedExecutives: [executives[0].id, executives[1].id],
        isOnCall: [executives[0].id: true, executives[1].id: false],
        itemsProcessedToday: 47,
        itemsProcessedWeek: 312,
        itemsProcessedMonth: 1103,
        avgResponseTime: 156,
        slaComplianceRate: 0.94,
        aiAcceptanceRate: 0.82,
        escalationRate: 0.11
    ),
    User(
        id: UUID(uuidString: "U002-...")!,
        name: "Mike Rodriguez",
        email: "mike@8vc.com",
        avatarURL: nil,
        role: .chiefOfStaff,
        supportedExecutives: [executives[0].id],
        isOnCall: [executives[0].id: false],
        itemsProcessedToday: 23,
        itemsProcessedWeek: 198,
        itemsProcessedMonth: 856,
        avgResponseTime: 203,
        slaComplianceRate: 0.91,
        aiAcceptanceRate: 0.78,
        escalationRate: 0.14
    ),
    User(
        id: UUID(uuidString: "U003-...")!,
        name: "Robin Kaufman",
        email: "robin@8vc.com",
        avatarURL: nil,
        role: .eaLead,
        supportedExecutives: [executives[0].id, executives[1].id, executives[2].id],
        isOnCall: [executives[0].id: false, executives[1].id: true, executives[2].id: true],
        itemsProcessedToday: 15,
        itemsProcessedWeek: 145,
        itemsProcessedMonth: 623,
        avgResponseTime: 138,
        slaComplianceRate: 0.97,
        aiAcceptanceRate: 0.85,
        escalationRate: 0.08
    ),
    User(
        id: UUID(uuidString: "U004-...")!,
        name: "Amy Zhang",
        email: "amy@8vc.com",
        avatarURL: nil,
        role: .ea,
        supportedExecutives: [executives[0].id],
        isOnCall: [executives[0].id: false],
        itemsProcessedToday: 31,
        itemsProcessedWeek: 224,
        itemsProcessedMonth: 945,
        avgResponseTime: 167,
        slaComplianceRate: 0.93,
        aiAcceptanceRate: 0.80,
        escalationRate: 0.12
    )
]

// Chiefs of Staff for draft requests
let dealsCoS = User(
    id: UUID(uuidString: "U005-...")!,
    name: "Blake Thompson",
    email: "blake@8vc.com",
    avatarURL: nil,
    role: .chiefOfStaff,
    ...
)

let policyCoS = User(
    id: UUID(uuidString: "U006-...")!,
    name: "Chris Martinez",
    email: "chris@ciceroinstitute.org",
    avatarURL: nil,
    role: .chiefOfStaff,
    ...
)
```

---

## Routes & Workflows

### Simple Routes (Handoffs)

```swift
let routes = [
    // Scheduling & Logistics
    Route(
        id: UUID(uuidString: "R001-...")!,
        name: "Scheduling & Logistics",
        description: "All requests for time, travel logistics, and calendar management.",
        destinations: [
            RouteDestination(id: UUID(), name: "Robin Kaufman", email: "robin@8vc.com", avatarURL: nil, type: .person),
            RouteDestination(id: UUID(), name: "Sarah Chen", email: "sarah@8vc.com", avatarURL: nil, type: .person),
            RouteDestination(id: UUID(), name: "Amy Zhang", email: "amy@8vc.com", avatarURL: nil, type: .person)
        ],
        inclusionCriteria: "Requests for time, board meetings, travel itineraries, dinner reservations, specific requests to 'find 15 minutes' or 'jump on a call.'",
        exclusionCriteria: "FYI updates without calendar action. Cold pitches asking for time (route to Deal Flow).",
        iconName: "calendar",
        color: "#3B82F6",
        isPending: false,
        createdBy: nil,
        approvedBy: nil,
        triggersWorkflow: false,
        workflowId: nil,
        autoRoutingEnabled: true,
        autoRoutingThreshold: 0.95,
        suggestionAccuracy: 0.87,
        messagesPerMonth: 68,
        messagesHandled: 65,
        messagesMissed: 3
    ),
    
    // AI Deals
    Route(
        id: UUID(uuidString: "R002-...")!,
        name: "AI Deals",
        description: "Investment opportunities in AI and ML companies.",
        destinations: [
            RouteDestination(id: UUID(), name: "AI Deals", email: "ai-deals@8vc.com", avatarURL: nil, type: .alias),
            RouteDestination(id: UUID(), name: "Deals Team", email: "deals@8vc.com", avatarURL: nil, type: .alias)
        ],
        inclusionCriteria: "Pitch decks, founder intros, investment memos for AI/ML, infrastructure, LLMs, applied AI.",
        exclusionCriteria: "AI consulting or vendor pitches. Portfolio updates about AI features.",
        iconName: "cpu",
        color: "#06B6D4",
        isPending: false,
        createdBy: nil,
        approvedBy: nil,
        triggersWorkflow: false,
        workflowId: nil,
        autoRoutingEnabled: false,
        autoRoutingThreshold: 0.95,
        suggestionAccuracy: 0.83,
        messagesPerMonth: 89,
        messagesHandled: 82,
        messagesMissed: 7
    ),
    
    // Defense Deals
    Route(
        id: UUID(uuidString: "R003-...")!,
        name: "Defense Deals",
        description: "Investment opportunities in defense tech and national security.",
        destinations: [
            RouteDestination(id: UUID(), name: "Defense Deals", email: "defense-deals@8vc.com", avatarURL: nil, type: .alias)
        ],
        inclusionCriteria: "Defense tech startups, government contracting, aerospace, autonomous systems.",
        exclusionCriteria: "General cybersecurity (route to Cyber). Consumer drones.",
        iconName: "shield",
        color: "#059669",
        isPending: false,
        ...
        suggestionAccuracy: 0.89,
        messagesPerMonth: 56,
        messagesHandled: 53,
        messagesMissed: 3
    ),
    
    // Portfolio Support
    Route(
        id: UUID(uuidString: "R004-...")!,
        name: "Portfolio Support",
        description: "Operational help and board-level updates from existing 8VC companies.",
        destinations: [
            RouteDestination(id: UUID(), name: "Portfolio Team", email: "portfolio@8vc.com", avatarURL: nil, type: .alias)
        ],
        inclusionCriteria: "Board materials, quarterly updates, intro requests from portfolio founders, hiring help.",
        exclusionCriteria: "New investment opportunities from portfolio (route to deals).",
        iconName: "building.2",
        color: "#8B5CF6",
        ...
        suggestionAccuracy: 0.91,
        messagesPerMonth: 45
    ),
    
    // Media & Communications
    Route(
        id: UUID(uuidString: "R005-...")!,
        name: "Media & Communications",
        description: "Press inquiries, podcast invites, and speaking requests.",
        destinations: [
            RouteDestination(id: UUID(), name: "Comms Team", email: "comms@8vc.com", avatarURL: nil, type: .alias)
        ],
        inclusionCriteria: "Interview requests, podcast invitations, speaking opportunities.",
        exclusionCriteria: "Advertising or sponsorship solicitations (Block).",
        iconName: "mic",
        color: "#EC4899",
        ...
        suggestionAccuracy: 0.94
    ),
    
    // Invoices
    Route(
        id: UUID(uuidString: "R006-...")!,
        name: "Invoices",
        description: "PDF invoices and payment requests.",
        destinations: [
            RouteDestination(id: UUID(), name: "Finance", email: "finance@8vc.com", avatarURL: nil, type: .alias)
        ],
        ...
        suggestionAccuracy: 0.96
    ),
    
    // LP Relations
    Route(
        id: UUID(uuidString: "R007-...")!,
        name: "LP Relations",
        description: "Communications with Limited Partners.",
        destinations: [
            RouteDestination(id: UUID(), name: "LP Team", email: "lp@8vc.com", avatarURL: nil, type: .alias)
        ],
        ...
        suggestionAccuracy: 0.92
    ),
    
    // Legal
    Route(
        id: UUID(uuidString: "R008-...")!,
        name: "Legal",
        description: "Quick legal questions (not full reviews).",
        destinations: [
            RouteDestination(id: UUID(), name: "Legal Team", email: "legal@8vc.com", avatarURL: nil, type: .alias)
        ],
        triggersWorkflow: false,
        ...
    ),
    
    // Policy (Cicero)
    Route(
        id: UUID(uuidString: "R009-...")!,
        name: "Policy",
        description: "Policy research and Cicero Institute initiatives.",
        destinations: [
            RouteDestination(id: UUID(), name: "Chris Martinez", email: "chris@ciceroinstitute.org", avatarURL: nil, type: .person)
        ],
        ...
    ),
    
    // Recruiting
    Route(
        id: UUID(uuidString: "R010-...")!,
        name: "Recruiting",
        description: "Hiring coordination for 8VC and portfolio.",
        destinations: [
            RouteDestination(id: UUID(), name: "Recruiting", email: "recruiting@8vc.com", avatarURL: nil, type: .alias)
        ],
        ...
    )
]
```

### Workflow-Triggering Routes

```swift
// Contract Review (triggers workflow)
let contractReviewRoute = Route(
    id: UUID(uuidString: "R011-...")!,
    name: "Contract Review",
    description: "Full contract reviews requiring multi-stage approval.",
    destinations: [
        RouteDestination(id: UUID(), name: "Legal Team", email: "legal@8vc.com", avatarURL: nil, type: .alias)
    ],
    inclusionCriteria: "New contracts, term sheets, employment agreements.",
    exclusionCriteria: "Quick legal questions (route to Legal).",
    triggersWorkflow: true,
    workflowId: contractReviewWorkflow.id,
    ...
)

// Vendor Onboarding (triggers workflow)
let vendorOnboardingRoute = Route(
    id: UUID(uuidString: "R012-...")!,
    name: "Vendor Onboarding",
    description: "New vendor setup and approval.",
    destinations: [
        RouteDestination(id: UUID(), name: "Ops Team", email: "ops@8vc.com", avatarURL: nil, type: .alias)
    ],
    triggersWorkflow: true,
    workflowId: vendorOnboardingWorkflow.id,
    ...
)
```

### Workflows

```swift
let workflows = [
    // Contract Review Workflow
    Workflow(
        id: UUID(uuidString: "WF001-...")!,
        name: "Contract Review",
        description: "Multi-stage contract review and approval process.",
        stages: [
            WorkflowStage(
                id: UUID(),
                name: "Initial Review",
                order: 0,
                description: "Legal team initial assessment",
                assignees: [/* legal team IDs */],
                assignmentLogic: .roundRobin,
                checklist: [
                    ChecklistItem(id: UUID(), title: "Review contract terms", isCompleted: false),
                    ChecklistItem(id: UUID(), title: "Flag concerning clauses", isCompleted: false),
                    ChecklistItem(id: UUID(), title: "Assess risk level", isCompleted: false)
                ],
                slaDuration: 86400 // 24 hours
            ),
            WorkflowStage(
                id: UUID(),
                name: "Redlines",
                order: 1,
                description: "Prepare redlined version",
                assignees: [/* legal team IDs */],
                assignmentLogic: .specific,
                checklist: [
                    ChecklistItem(id: UUID(), title: "Draft redlines", isCompleted: false),
                    ChecklistItem(id: UUID(), title: "Review with senior counsel", isCompleted: false)
                ],
                slaDuration: 172800 // 48 hours
            ),
            WorkflowStage(
                id: UUID(),
                name: "Executive Approval",
                order: 2,
                description: "Final approval from Joe",
                assignees: [executives[0].id],
                assignmentLogic: .specific,
                checklist: [
                    ChecklistItem(id: UUID(), title: "Executive review", isCompleted: false),
                    ChecklistItem(id: UUID(), title: "Sign-off", isCompleted: false)
                ],
                slaDuration: 86400 // 24 hours
            )
        ],
        createdBy: nil,
        isActive: true
    ),
    
    // Vendor Onboarding Workflow
    Workflow(
        id: UUID(uuidString: "WF002-...")!,
        name: "Vendor Onboarding",
        description: "New vendor setup and compliance.",
        stages: [
            WorkflowStage(
                id: UUID(),
                name: "Initial Review",
                order: 0,
                description: "Ops team reviews vendor request",
                assignees: [/* ops team IDs */],
                assignmentLogic: .roundRobin,
                checklist: [
                    ChecklistItem(id: UUID(), title: "Verify vendor information", isCompleted: false),
                    ChecklistItem(id: UUID(), title: "Check existing vendor list", isCompleted: false)
                ],
                slaDuration: 43200 // 12 hours
            ),
            WorkflowStage(
                id: UUID(),
                name: "Compliance Check",
                order: 1,
                description: "Legal/compliance review",
                assignees: [/* legal team IDs */],
                assignmentLogic: .roundRobin,
                checklist: [
                    ChecklistItem(id: UUID(), title: "W-9 received", isCompleted: false),
                    ChecklistItem(id: UUID(), title: "Insurance verified", isCompleted: false),
                    ChecklistItem(id: UUID(), title: "Background check", isCompleted: false)
                ],
                slaDuration: 172800 // 48 hours
            ),
            WorkflowStage(
                id: UUID(),
                name: "System Setup",
                order: 2,
                description: "IT adds vendor to systems",
                assignees: [/* IT team IDs */],
                assignmentLogic: .roundRobin,
                checklist: [
                    ChecklistItem(id: UUID(), title: "Add to AP system", isCompleted: false),
                    ChecklistItem(id: UUID(), title: "Create vendor portal access", isCompleted: false)
                ],
                slaDuration: 86400 // 24 hours
            ),
            WorkflowStage(
                id: UUID(),
                name: "Confirmation",
                order: 3,
                description: "Notify vendor of setup completion",
                assignees: [/* ops team IDs */],
                assignmentLogic: .specific,
                checklist: [
                    ChecklistItem(id: UUID(), title: "Send welcome email", isCompleted: false)
                ],
                slaDuration: 14400 // 4 hours
            )
        ],
        createdBy: nil,
        isActive: true
    )
]
```

---

## Topics

```swift
let topics = [
    // Active time-bound topic
    Topic(
        id: UUID(uuidString: "T001-...")!,
        name: "Series B Close",
        definition: "All emails related to the NeuralTech Series B investment closing.",
        keywords: ["NeuralTech", "Series B", "term sheet", "closing docs"],
        priorityBoost: .high,
        slaOverride: 300, // 5 minutes
        routingEffect: [routes.first { $0.name == "AI Deals" }!.id],
        expiresAt: Date().addingTimeInterval(1209600), // 2 weeks
        isActive: true,
        alertRecipients: [executives[0].id, users[0].id],
        alertChannels: [.push, .slack],
        alertThreshold: .everyMatch,
        confidentialityLevel: .restricted,
        visibleTo: [executives[0].id, users[0].id, users[1].id],
        createdBy: users[0].id,
        createdAt: Date().addingTimeInterval(-86400),
        approvedBy: executives[0].id
    ),
    
    // Permanent topic
    Topic(
        id: UUID(uuidString: "T002-...")!,
        name: "Board Meetings",
        definition: "Communications about board meetings for any company.",
        keywords: ["board meeting", "board materials", "board deck", "board packet"],
        priorityBoost: .high,
        slaOverride: nil, // Use route SLA
        routingEffect: nil,
        expiresAt: nil, // Permanent
        isActive: true,
        alertRecipients: [users[0].id],
        alertChannels: [.push],
        alertThreshold: .everyMatch,
        confidentialityLevel: .open,
        visibleTo: nil, // Everyone
        createdBy: users[2].id,
        createdAt: Date().addingTimeInterval(-2592000),
        approvedBy: executives[0].id
    ),
    
    // Confidential topic
    Topic(
        id: UUID(uuidString: "T003-...")!,
        name: "Project Phoenix",
        definition: "Confidential acquisition target discussions.",
        keywords: ["Phoenix", "acquisition", "target company"],
        priorityBoost: .critical,
        slaOverride: 180, // 3 minutes
        routingEffect: nil, // Goes to Joe directly
        expiresAt: nil,
        isActive: true,
        alertRecipients: [executives[0].id],
        alertChannels: [.push, .text],
        alertThreshold: .everyMatch,
        confidentialityLevel: .confidential,
        visibleTo: [executives[0].id], // Joe only
        createdBy: executives[0].id,
        createdAt: Date().addingTimeInterval(-604800),
        approvedBy: nil
    ),
    
    // Reporting topic (no routing effect)
    Topic(
        id: UUID(uuidString: "T004-...")!,
        name: "Competitor Activity",
        definition: "Mentions of key competitors in market.",
        keywords: ["a16z", "Sequoia", "Founders Fund", "Benchmark"],
        priorityBoost: nil,
        slaOverride: nil,
        routingEffect: nil,
        expiresAt: nil,
        isActive: true,
        alertRecipients: [executives[0].id],
        alertChannels: [.email], // Daily digest only
        alertThreshold: .dailyDigest,
        confidentialityLevel: .open,
        visibleTo: nil,
        createdBy: users[1].id,
        createdAt: Date().addingTimeInterval(-1209600),
        approvedBy: executives[0].id
    ),
    
    // Pending approval topic
    Topic(
        id: UUID(uuidString: "T005-...")!,
        name: "Cicero Texas Initiative",
        definition: "Policy work related to Texas state initiatives.",
        keywords: ["Texas", "Austin", "state legislature", "policy reform"],
        priorityBoost: .normal,
        slaOverride: nil,
        routingEffect: [routes.first { $0.name == "Policy" }!.id],
        expiresAt: Date().addingTimeInterval(7776000), // 90 days
        isActive: false, // Pending approval
        alertRecipients: [users[1].id],
        alertChannels: [.push],
        alertThreshold: .everyMatch,
        confidentialityLevel: .open,
        visibleTo: nil,
        createdBy: users[0].id,
        createdAt: Date().addingTimeInterval(-3600),
        approvedBy: nil // Pending
    )
]
```

---

## Senders & Person Graph

### VIP External Contacts

```swift
let vipSenders = [
    (
        sender: Sender(
            id: UUID(uuidString: "S001-...")!,
            name: "Elon Musk",
            email: "elon@tesla.com",
            organization: "Tesla / SpaceX",
            avatarURL: nil,
            listType: .whitelist,
            isVerifiedDomain: true,
            aiContext: "CEO of Tesla and SpaceX. Known personally."
        ),
        personGraph: PersonGraph(
            id: UUID(),
            senderId: /* S001 */,
            isVIP: true,
            vipNotes: "Respond immediately. Personal relationship.",
            totalInteractions: 47,
            lastInteractionDate: Date().addingTimeInterval(-259200),
            interactionTrend: .stable,
            associatedTopics: [],
            associatedProcesses: [],
            relationshipNotes: "Co-investor in several deals. Met at Stanford.",
            relationshipType: .other,
            avgResponseTime: nil,
            responseRate: nil,
            lastEditedBy: users[0].id,
            lastEditedAt: Date().addingTimeInterval(-86400)
        )
    ),
    (
        sender: Sender(
            id: UUID(uuidString: "S002-...")!,
            name: "Peter Thiel",
            email: "peter@thielfoundation.org",
            organization: "Thiel Foundation",
            avatarURL: nil,
            listType: .whitelist,
            isVerifiedDomain: true,
            aiContext: "Investor, Palantir co-founder. Close relationship."
        ),
        personGraph: PersonGraph(
            id: UUID(),
            senderId: /* S002 */,
            isVIP: true,
            vipNotes: "Palantir co-founder. Always high priority.",
            totalInteractions: 89,
            lastInteractionDate: Date().addingTimeInterval(-172800),
            interactionTrend: .stable,
            associatedTopics: [],
            associatedProcesses: [],
            relationshipNotes: "Co-founded Palantir together.",
            relationshipType: .boardMember,
            ...
        )
    ),
    (
        sender: Sender(
            id: UUID(uuidString: "S003-...")!,
            name: "Palmer Luckey",
            email: "palmer@anduril.com",
            organization: "Anduril",
            avatarURL: nil,
            listType: .whitelist,
            isVerifiedDomain: true,
            aiContext: "Anduril founder, defense tech, 8VC portfolio."
        ),
        personGraph: PersonGraph(
            id: UUID(),
            senderId: /* S003 */,
            isVIP: true,
            vipNotes: "Portfolio company founder. Board member.",
            totalInteractions: 156,
            lastInteractionDate: Date().addingTimeInterval(-86400),
            interactionTrend: .increasing,
            associatedTopics: [topics[1].id], // Board Meetings
            associatedProcesses: [routes[3].id], // Portfolio Support
            relationshipNotes: "Led Series A. Board observer.",
            relationshipType: .portfolioFounder,
            ...
        )
    )
]

// Portfolio Founders (VIP)
let portfolioFounderSenders = [
    "Travis Moore" -> "travis@saronic.com" -> "Saronic CEO, autonomous vessels",
    "Eric Glyman" -> "eric@ramp.com" -> "Ramp co-founder, corporate cards",
    "Alexandr Wang" -> "alex@scale.com" -> "Scale AI CEO",
    "Trae Stephens" -> "trae@anduril.com" -> "Anduril co-founder",
    // ... all portfolio founders
]

// LP Contacts
let lpSenders = [
    "Michael Dorsey" -> "mdorsey@calpers.ca.gov" -> "CalPERS, existing LP",
    "Jennifer Walsh" -> "jwalsh@yale.edu" -> "Yale Endowment",
    // ... LP contacts
]
```

### Internal VIPs

```swift
let internalVIPs = [
    (
        sender: Sender(
            id: UUID(uuidString: "S100-...")!,
            name: "Kevin Niechen",
            email: "kevin@8vc.com",
            organization: "8VC",
            avatarURL: nil,
            listType: .whitelist,
            isVerifiedDomain: true,
            aiContext: "8VC Partner"
        ),
        personGraph: PersonGraph(
            id: UUID(),
            senderId: /* S100 */,
            isVIP: true,
            vipNotes: "8VC Partner. Always priority.",
            totalInteractions: 1245,
            lastInteractionDate: Date().addingTimeInterval(-3600),
            interactionTrend: .stable,
            associatedTopics: [],
            associatedProcesses: [routes[1].id, routes[2].id], // AI Deals, Defense Deals
            relationshipNotes: nil,
            relationshipType: .partner,
            avgResponseTime: 342, // 5.7 minutes avg
            responseRate: 0.98,
            ...
        )
    )
]
```

### Private Contacts

```swift
let privateSenders = [
    Sender(
        id: UUID(uuidString: "S200-...")!,
        name: "Tayler Lonsdale",
        email: "tayler@gmail.com",
        organization: nil,
        avatarURL: nil,
        listType: .privateList,
        isVerifiedDomain: false,
        aiContext: "Personal - spouse"
    ),
    Sender(
        id: UUID(uuidString: "S201-...")!,
        name: "Dr. Michael Chen",
        email: "mchen@stanfordhealth.org",
        organization: "Stanford Health",
        avatarURL: nil,
        listType: .privateList,
        isVerifiedDomain: true,
        aiContext: "Personal - medical"
    )
]
```

### Unknown Senders (For Queue)

```swift
let unknownSenders = [
    // High-quality unknown
    Sender(
        id: UUID(uuidString: "S300-...")!,
        name: "David Park",
        email: "david@neuraltech.ai",
        organization: "NeuralTech",
        avatarURL: nil,
        listType: .unknown,
        isVerifiedDomain: true,
        aiContext: "AI startup founder, Stanford PhD. Strong metrics."
    ),
    
    // Government
    Sender(
        id: UUID(uuidString: "S301-...")!,
        name: "Office of Senator Scott",
        email: "scheduling@scott.senate.gov",
        organization: "US Senate",
        avatarURL: nil,
        listType: .unknown,
        isVerifiedDomain: true,
        aiContext: "US Senator's office - government official"
    ),
    
    // Spam
    Sender(
        id: UUID(uuidString: "S302-...")!,
        name: "Marketing Team",
        email: "offers@salesforce-promo.net",
        organization: nil,
        avatarURL: nil,
        listType: .unknown,
        isVerifiedDomain: false,
        aiContext: "Likely phishing - fake Salesforce domain"
    )
]
```

---

## SLA Configurations

```swift
let slaConfigs = [
    // System default (Joe's 10-minute standard)
    SLAConfig(
        id: UUID(),
        name: "System Default",
        duration: 600, // 10 minutes
        scope: .system,
        scopeId: nil,
        createdBy: nil,
        isDefault: true
    ),
    
    // Per-sender: Elon gets 3 minutes
    SLAConfig(
        id: UUID(),
        name: "Elon Musk",
        duration: 180, // 3 minutes
        scope: .sender,
        scopeId: vipSenders[0].sender.id,
        createdBy: users[0].id,
        isDefault: false
    ),
    
    // Per-process: LP Relations gets 30 minutes
    SLAConfig(
        id: UUID(),
        name: "LP Relations",
        duration: 1800, // 30 minutes
        scope: .process,
        scopeId: routes.first { $0.name == "LP Relations" }!.id,
        createdBy: users[2].id,
        isDefault: false
    ),
    
    // Per-process: Invoices gets 2 hours
    SLAConfig(
        id: UUID(),
        name: "Invoices",
        duration: 7200, // 2 hours
        scope: .process,
        scopeId: routes.first { $0.name == "Invoices" }!.id,
        createdBy: users[2].id,
        isDefault: false
    )
    
    // Note: Topic SLAs are defined in the Topic model itself
]
```

---

## Queue Items by Category

### High Confidence (Swipe-Right Ready)

```swift
// AI Deal Pitch
let aiDealItem = QueueItem(
    id: UUID(),
    executiveId: executives[0].id,
    thread: EmailThread(
        id: UUID(),
        emails: [
            Email(
                id: UUID(),
                sender: unknownSenders[0], // David Park
                recipients: ["joe@8vc.com"],
                subject: "NeuralTech - Series A, AI Infrastructure",
                body: """
                Hi Joe,
                
                I'm David Park, founder of NeuralTech. We're building infrastructure for deploying LLMs at enterprise scale with 10x better cost efficiency.
                
                Quick background:
                - Stanford CS PhD, former Google Brain
                - $2M ARR, 40% MoM growth
                - Customers: Stripe, Notion, Figma
                
                Would love 20 minutes to share our vision.
                
                Best,
                David
                """,
                bodyPreview: "I'm David Park, founder of NeuralTech...",
                timestamp: Date().addingTimeInterval(-300),
                attachments: [
                    Attachment(id: UUID(), filename: "NeuralTech_Deck.pdf", fileType: "pdf", fileSize: 4500000, previewURL: nil)
                ],
                isHighlighted: true
            )
        ],
        highlightedEmailId: /* email ID */
    ),
    sender: unknownSenders[0],
    personGraph: nil, // Unknown sender
    aiSuggestion: AISuggestion(
        screeningAction: .allowOnce,
        suggestedRoutes: [routes[1].id], // AI Deals
        reasoning: "AI infrastructure with strong metrics. Stanford PhD founder. Matches 8VC thesis.",
        confidence: .high,
        basedOnRuleId: routes[1].id,
        generatedNote: "Strong AI infra pitch - Stanford PhD, $2M ARR, enterprise customers."
    ),
    receivedAt: Date().addingTimeInterval(-300),
    slaDeadline: Date().addingTimeInterval(300),
    viewingBy: nil
)
```

### Medium Confidence

```swift
// Defense Deal - needs review but swipeable
let defenseDealItem = QueueItem(
    ...
    aiSuggestion: AISuggestion(
        screeningAction: .allowOnce,
        suggestedRoutes: [routes[2].id], // Defense Deals
        reasoning: "Counter-drone defense with gov contracts. However, unclear differentiation from Anduril.",
        confidence: .medium,
        ...
    ),
    ...
)
```

### Low Confidence (Must Tap)

```swift
// Ambiguous request
let ambiguousItem = QueueItem(
    ...
    aiSuggestion: AISuggestion(
        screeningAction: nil, // AI unsure
        suggestedRoutes: [routes[7].id, routes[3].id], // Legal, Portfolio
        reasoning: "Could be legal question or portfolio support. Needs human review.",
        confidence: .low,
        ...
    ),
    ...
)
```

### Topic-Matched Items

```swift
// Series B Close topic match
let topicMatchItem = QueueItem(
    ...
    // This item matches "Series B Close" topic
    // SLA should be 5 minutes per topic config
    ...
)
```

---

## Tracked Items

### Handoffs

```swift
let trackedHandoffs = [
    TrackedItem(
        id: UUID(),
        type: .handoff,
        originalItem: /* queue item */,
        actionTaken: .allowOnce,
        routedTo: [routes[1].id], // AI Deals
        note: "Strong founder, worth a call",
        routedAt: Date().addingTimeInterval(-1800),
        routedBy: users[0].id,
        status: .pending,
        statusUpdatedAt: Date().addingTimeInterval(-1800),
        currentOwner: nil,
        workflowId: nil,
        currentStageId: nil
    ),
    TrackedItem(
        ...
        status: .opened,
        statusUpdatedAt: Date().addingTimeInterval(-3600),
        currentOwner: users[1].id,
        ...
    ),
    TrackedItem(
        ...
        status: .slaBreach,
        ...
    )
]
```

### Workflow Instances

```swift
let workflowInstances = [
    // Contract Review in progress
    WorkflowInstance(
        id: UUID(),
        workflowId: workflows[0].id, // Contract Review
        trackedItemId: /* tracked item ID */,
        currentStageId: workflows[0].stages[1].id, // Redlines stage
        stageHistory: [
            StageTransition(fromStageId: nil, toStageId: workflows[0].stages[0].id, transitionedAt: Date().addingTimeInterval(-172800), transitionedBy: users[0].id, note: nil),
            StageTransition(fromStageId: workflows[0].stages[0].id, toStageId: workflows[0].stages[1].id, transitionedAt: Date().addingTimeInterval(-86400), transitionedBy: /* legal ID */, note: "Initial review complete, proceeding to redlines")
        ],
        checklistProgress: [
            workflows[0].stages[0].checklist[0].id: true,
            workflows[0].stages[0].checklist[1].id: true,
            workflows[0].stages[0].checklist[2].id: true,
            workflows[0].stages[1].checklist[0].id: false,
            workflows[0].stages[1].checklist[1].id: false
        ],
        startedAt: Date().addingTimeInterval(-172800),
        completedAt: nil
    )
]
```

---

## Memories

```swift
let memories = [
    // Route memory - learned correction
    Memory(
        id: UUID(),
        type: .route,
        associatedId: routes[1].id, // AI Deals
        learnedAt: Date().addingTimeInterval(-604800),
        description: "AI consulting services should be blocked, not routed to AI Deals.",
        sourceEmailId: /* email ID */,
        aiSuggestion: AISuggestion(
            screeningAction: .allowOnce,
            suggestedRoutes: [routes[1].id],
            reasoning: "Email mentions AI services",
            confidence: .medium,
            ...
        ),
        humanAction: Memory.HumanAction(
            screeningAction: .block,
            selectedRoutes: [],
            note: nil
        ),
        explicitFeedback: "This is a consulting pitch, not a startup",
        confidence: 0.95
    ),
    
    // Topic memory
    Memory(
        id: UUID(),
        type: .topic,
        associatedId: topics[0].id, // Series B Close
        learnedAt: Date().addingTimeInterval(-259200),
        description: "Emails from Sequoia about NeuralTech should trigger Series B topic.",
        ...
    ),
    
    // Person memory
    Memory(
        id: UUID(),
        type: .person,
        associatedId: vipSenders[0].sender.id, // Elon
        learnedAt: Date().addingTimeInterval(-1209600),
        description: "Elon's assistant emails should also be treated as high priority.",
        ...
    ),
    
    // Screening memory
    Memory(
        id: UUID(),
        type: .screening,
        associatedId: nil,
        learnedAt: Date().addingTimeInterval(-86400),
        description: "Paperless Post invitations for SF-based events should always be surfaced.",
        ...
    )
]
```

---

## Draft Requests

```swift
let draftRequests = [
    // Completed draft
    DraftRequest(
        id: UUID(),
        originalItemId: /* queue item */,
        originalThreadId: /* thread */,
        requestedBy: users[0].id,
        requestedAt: Date().addingTimeInterval(-14400),
        drafter: dealsCoS.id,
        drafterNote: "Please draft a polite decline",
        templateId: nil,
        status: .completed,
        draftReceivedAt: Date().addingTimeInterval(-7200),
        draftEmailId: /* draft email ID */,
        attributionConfirmedBy: nil, // Auto-attributed
        sentToExecutiveAt: Date().addingTimeInterval(-7200),
        executiveId: executives[0].id
    ),
    
    // Pending draft
    DraftRequest(
        id: UUID(),
        ...
        status: .pending,
        draftReceivedAt: nil,
        ...
    ),
    
    // Needs attribution
    DraftRequest(
        id: UUID(),
        ...
        status: .needsAttribution,
        draftReceivedAt: Date().addingTimeInterval(-1800),
        attributionConfirmedBy: nil,
        ...
    )
]
```

---

## Audit Log Examples

```swift
let auditLogEntries = [
    AuditLogEntry(
        id: UUID(),
        action: .screened,
        performedBy: users[0].id,
        performedAt: Date().addingTimeInterval(-3600),
        targetType: "queueItem",
        targetId: /* item ID */,
        details: [
            "screeningAction": "allowOnce",
            "aiSuggestionAccepted": "true",
            "confidence": "high"
        ],
        executiveId: executives[0].id
    ),
    AuditLogEntry(
        id: UUID(),
        action: .senderEnriched,
        performedBy: users[0].id,
        performedAt: Date().addingTimeInterval(-7200),
        targetType: "sender",
        targetId: /* sender ID */,
        details: [
            "field": "isVIP",
            "oldValue": "false",
            "newValue": "true"
        ],
        executiveId: executives[0].id
    ),
    AuditLogEntry(
        id: UUID(),
        action: .autoRouted,
        performedBy: /* system ID */,
        performedAt: Date().addingTimeInterval(-1800),
        targetType: "queueItem",
        targetId: /* item ID */,
        details: [
            "route": "Invoices",
            "confidence": "0.98"
        ],
        executiveId: executives[0].id
    ),
    AuditLogEntry(
        id: UUID(),
        action: .topicCreated,
        performedBy: users[0].id,
        performedAt: Date().addingTimeInterval(-86400),
        targetType: "topic",
        targetId: topics[0].id,
        details: [
            "name": "Series B Close",
            "expiration": "2 weeks"
        ],
        executiveId: executives[0].id
    )
]
```

---

## Implementation Notes

### Data Generation Strategy

1. **Use factories** for generating items with realistic variations
2. **Realistic timestamps** across time ranges
3. **SLA variety** - some at risk, some overdue, most healthy
4. **Confidence distribution** - ~60% high, ~30% medium, ~10% low
5. **Thread depth** - mostly single email, ~20% with 2-3 messages

### Data Volumes

| Entity | Count | Notes |
|--------|-------|-------|
| Executives | 3 | Joe primary |
| Users (EAs) | 6 | Include CoS for drafts |
| Routes | 12 | 10 handoffs, 2 workflows |
| Workflows | 2 | Contract Review, Vendor Onboarding |
| Topics | 5 | Mix of time-bound and permanent |
| Senders | 100+ | VIPs, portfolio, LPs, unknown, spam |
| Queue Items | 50 | For demo flow |
| Tracked Items | 30 | Various statuses |
| Memories | 15 | Across all types |
| Draft Requests | 5 | Various statuses |
| Audit Logs | 50 | Recent activity |

### File Organization

```
DummyData/
├── DummyExecutives.swift
├── DummyUsers.swift
├── DummyRoutes.swift
├── DummyWorkflows.swift
├── DummyTopics.swift
├── DummySenders.swift
├── DummyPersonGraphs.swift
├── DummySLAConfigs.swift
├── DummyQueueItems.swift
├── DummyTrackedItems.swift
├── DummyMemories.swift
├── DummyDraftRequests.swift
├── DummyAuditLogs.swift
└── DummyData.swift (aggregates all)
```

### Loading Strategy

```swift
final class DummyData {
    static let executives = DummyExecutives.all
    static let users = DummyUsers.all
    static let routes = DummyRoutes.all
    static let workflows = DummyWorkflows.all
    static let topics = DummyTopics.all
    static let senders = DummySenders.all
    static let personGraphs = DummyPersonGraphs.all
    static let slaConfigs = DummySLAConfigs.all
    static let queueItems = DummyQueueItems.all
    static let trackedItems = DummyTrackedItems.all
    static let memories = DummyMemories.all
    static let draftRequests = DummyDraftRequests.all
    static let auditLogs = DummyAuditLogs.all
    
    static let currentUser = users[0] // Sarah Chen
}
```

