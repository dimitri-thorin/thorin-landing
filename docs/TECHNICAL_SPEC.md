# Thorin iOS — Technical Implementation Spec

**Purpose:** Implementation guide for building the Thorin iOS prototype with Claude Code  
**Target:** Working prototype with dummy data for TestFlight distribution  
**Version:** 2.0  
**Last Updated:** December 31, 2024

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Project Structure](#project-structure)
3. [Implementation Phases](#implementation-phases)
4. [Data Models](#data-models)
5. [Navigation Implementation](#navigation-implementation)
6. [Core View Components](#core-view-components)
7. [State Management](#state-management)
8. [Services](#services)
9. [Haptics & Sound](#haptics--sound)
10. [Widgets & Live Activity](#widgets--live-activity)
11. [Testing Strategy](#testing-strategy)

---

## Architecture Overview

### Pattern: MVVM with @Observable (iOS 17+)

```
┌─────────────────────────────────────────────────────────────┐
│                        Views (SwiftUI)                       │
│  MainTabView → Queue, TrackedItems, Playbook, Reports, Settings │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    ViewModels (@Observable)                  │
│  AppViewModel, QueueVM, TrackedItemsVM, PlaybookVM, etc.    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                         Services                             │
│  DataService, AuthService, HapticService, SoundService, etc.│
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                          Models                              │
│  Executive, QueueItem, TrackedItem, Route, Topic, etc.      │
└─────────────────────────────────────────────────────────────┘
```

### Key Technologies

| Technology | Purpose |
|------------|---------|
| SwiftUI | All UI |
| @Observable | State management (iOS 17+) |
| Swift Concurrency | async/await for data operations |
| WidgetKit | Home/Lock screen widgets |
| ActivityKit | Live Activities |
| LocalAuthentication | Face ID / Touch ID |
| AVFoundation | Sound playback |
| CoreHaptics | Custom haptic patterns |
| Speech | Voice-to-text for notes |

---

## Project Structure

```
Thorin/
├── ThorinApp.swift
├── Models/
│   ├── Executive.swift
│   ├── User.swift
│   ├── Email.swift
│   ├── EmailThread.swift
│   ├── Sender.swift
│   ├── PersonGraph.swift
│   ├── QueueItem.swift
│   ├── TrackedItem.swift
│   ├── Route.swift
│   ├── Workflow.swift
│   ├── WorkflowStage.swift
│   ├── Topic.swift
│   ├── SLAConfig.swift
│   ├── Memory.swift
│   ├── AISuggestion.swift
│   ├── DraftRequest.swift
│   ├── AuditLogEntry.swift
│   └── Enums/
│       ├── ScreeningAction.swift
│       ├── ConfidenceLevel.swift
│       ├── TrackedItemStatus.swift
│       ├── TrackedItemType.swift
│       ├── SenderListType.swift
│       └── NotificationChannel.swift
├── ViewModels/
│   ├── AppViewModel.swift
│   ├── AuthViewModel.swift
│   ├── QueueViewModel.swift
│   ├── TrackedItemsViewModel.swift
│   ├── PlaybookViewModel.swift
│   ├── ReportsViewModel.swift
│   ├── SettingsViewModel.swift
│   ├── CardDetailViewModel.swift
│   └── SenderProfileViewModel.swift
├── Views/
│   ├── MainTabView.swift
│   ├── Queue/
│   │   ├── QueueView.swift
│   │   ├── QueueCardView.swift
│   │   ├── CardStackView.swift
│   │   └── SwipeableCardView.swift
│   ├── Detail/
│   │   ├── DetailSheetView.swift
│   │   ├── ThreadView.swift
│   │   ├── AttachmentView.swift
│   │   ├── ScreeningOptionsView.swift
│   │   ├── RoutingOptionsView.swift
│   │   ├── NoteInputView.swift
│   │   └── SenderProfileSheet.swift
│   ├── TrackedItems/
│   │   ├── TrackedItemsView.swift
│   │   ├── TrackedItemRow.swift
│   │   ├── TrackedItemDetailView.swift
│   │   ├── HandoffDetailView.swift
│   │   └── WorkflowDetailView.swift
│   ├── Playbook/
│   │   ├── PlaybookView.swift
│   │   ├── Routes/
│   │   │   ├── RoutesListView.swift
│   │   │   ├── RouteDetailView.swift
│   │   │   ├── RouteOverviewTab.swift
│   │   │   ├── RoutePerformanceTab.swift
│   │   │   ├── RouteMemoryTab.swift
│   │   │   └── AddRouteView.swift
│   │   ├── Topics/
│   │   │   ├── TopicsListView.swift
│   │   │   ├── TopicDetailView.swift
│   │   │   └── AddTopicView.swift
│   │   ├── People/
│   │   │   ├── PeopleListView.swift
│   │   │   ├── PersonDetailView.swift
│   │   │   └── PersonEditView.swift
│   │   ├── SLAs/
│   │   │   ├── SLAsListView.swift
│   │   │   └── SLADetailView.swift
│   │   └── Memories/
│   │       ├── MemoriesListView.swift
│   │       └── MemoryDetailView.swift
│   ├── Reports/
│   │   ├── ReportsView.swift
│   │   ├── ExecutiveDashboardView.swift
│   │   ├── EALeadDashboardView.swift
│   │   ├── MyStatsView.swift
│   │   └── DrillDownListView.swift
│   ├── Settings/
│   │   ├── SettingsView.swift
│   │   ├── ProfileView.swift
│   │   ├── NotificationSettingsView.swift
│   │   ├── PrivateListView.swift
│   │   ├── OnCallStatusView.swift
│   │   ├── AuditLogsView.swift
│   │   └── AdminView.swift
│   ├── Auth/
│   │   ├── LoginView.swift
│   │   └── BiometricPromptView.swift
│   ├── Onboarding/
│   │   ├── OnboardingView.swift
│   │   └── OnboardingPageView.swift
│   └── Components/
│       ├── ExecutivePickerView.swift
│       ├── ConfidenceBadge.swift
│       ├── VIPBadge.swift
│       ├── SLAIndicator.swift
│       ├── UndoToastView.swift
│       ├── NotePromptView.swift
│       ├── SenderAvatarView.swift
│       ├── AttachmentIndicator.swift
│       ├── ViewingIndicator.swift
│       ├── TopicPill.swift
│       ├── RouteTile.swift
│       ├── WorkflowProgressView.swift
│       └── EmptyStateView.swift
├── Services/
│   ├── DataService.swift
│   ├── AuthService.swift
│   ├── HapticService.swift
│   ├── SoundService.swift
│   ├── NotificationService.swift
│   ├── SpeechService.swift
│   └── AnalyticsService.swift
├── Utilities/
│   ├── Extensions/
│   │   ├── Date+Extensions.swift
│   │   ├── Color+Radix.swift
│   │   └── View+Extensions.swift
│   └── Helpers/
│       ├── SLACalculator.swift
│       └── TimeFormatter.swift
├── Resources/
│   ├── Assets.xcassets
│   ├── Sounds/
│   │   ├── swipe_right.wav
│   │   ├── swipe_left.wav
│   │   └── undo.wav
│   └── Localizable.strings
├── ThorinWidget/
│   ├── ThorinWidget.swift
│   ├── QueueCountWidget.swift
│   └── WidgetEntryView.swift
└── ThorinLiveActivity/
    ├── SLALiveActivity.swift
    └── SLAActivityView.swift
```

---

## Implementation Phases

### Phase 1: Foundation (Days 1-2)

| Task | Est. |
|------|------|
| Project setup with iOS 17 target | 1h |
| Define all data models | 3h |
| Create DataService with dummy data | 4h |
| Implement Color+Radix extension | 1h |
| Basic app structure | 1h |

### Phase 2: Navigation & Shell (Day 2)

| Task | Est. |
|------|------|
| MainTabView with 5 tabs | 2h |
| Executive picker component | 2h |
| AppViewModel global state | 2h |

### Phase 3: Queue & Triage (Days 3-5)

| Task | Est. |
|------|------|
| SwipeableCardView with gestures | 4h |
| CardStackView management | 3h |
| QueueCardView design | 3h |
| Confidence-based swipe blocking | 2h |
| DetailSheetView (bottom sheet) | 4h |
| ThreadView component | 2h |
| ScreeningOptionsView tiles | 2h |
| RoutingOptionsView multi-select | 2h |
| NoteInputView with voice | 3h |
| NotePromptView (swipe left) | 2h |
| UndoToast with 30s timer | 2h |
| SenderProfileSheet | 3h |

### Phase 4: Tracked Items (Days 5-6)

| Task | Est. |
|------|------|
| TrackedItemsView with filters | 3h |
| TrackedItemRow with status | 2h |
| HandoffDetailView | 2h |
| WorkflowDetailView with stages | 3h |
| WorkflowProgressView component | 2h |
| Nudge/Escalate actions | 2h |

### Phase 5: Playbook (Days 6-8)

| Task | Est. |
|------|------|
| PlaybookView with sub-nav | 2h |
| RoutesListView | 2h |
| RouteDetailView with tabs | 3h |
| RoutePerformanceTab | 2h |
| RouteMemoryTab | 2h |
| AddRouteView | 2h |
| TopicsListView | 2h |
| TopicDetailView | 2h |
| AddTopicView with expiration | 3h |
| PeopleListView with search | 2h |
| PersonDetailView (Person Graph) | 3h |
| PersonEditView | 2h |
| SLAsListView (hierarchy) | 2h |
| MemoriesListView | 2h |
| MemoryDetailView | 1h |

### Phase 6: Reports (Days 8-9)

| Task | Est. |
|------|------|
| ReportsView with role detection | 2h |
| ExecutiveDashboardView | 3h |
| EALeadDashboardView | 3h |
| MyStatsView | 2h |
| DrillDownListView | 2h |

### Phase 7: Settings & Auth (Days 9-10)

| Task | Est. |
|------|------|
| SettingsView structure | 2h |
| Mock OAuth flow | 2h |
| Biometric auth | 2h |
| NotificationSettingsView | 2h |
| PrivateListView | 2h |
| OnCallStatusView | 1h |
| AuditLogsView | 2h |
| AdminView | 2h |

### Phase 8: Haptics & Polish (Day 10)

| Task | Est. |
|------|------|
| HapticService patterns | 2h |
| SoundService | 2h |
| Dark mode pass | 2h |
| Empty states | 2h |
| Error states | 2h |

### Phase 9: Widgets & Live Activity (Day 11)

| Task | Est. |
|------|------|
| Widget extension setup | 1h |
| QueueCountWidget (small/medium) | 3h |
| Lock screen widget | 2h |
| SLALiveActivity | 4h |

### Phase 10: Onboarding & Final (Day 12)

| Task | Est. |
|------|------|
| OnboardingView carousel | 2h |
| Permission requests | 2h |
| Accessibility audit | 3h |
| Performance optimization | 2h |
| Final testing | 3h |

---

## Data Models

### Executive.swift

```swift
import Foundation

struct Executive: Identifiable, Hashable, Codable {
    let id: UUID
    let name: String
    let email: String
    let avatarURL: URL?
    var queueCount: Int
    
    var initials: String {
        name.split(separator: " ")
            .prefix(2)
            .compactMap { $0.first }
            .map(String.init)
            .joined()
    }
}
```

### User.swift

```swift
import Foundation

enum UserRole: String, Codable, CaseIterable {
    case executive
    case chiefOfStaff
    case eaLead
    case ea
}

struct User: Identifiable, Hashable, Codable {
    let id: UUID
    let name: String
    let email: String
    let avatarURL: URL?
    let role: UserRole
    let supportedExecutives: [UUID]
    var isOnCall: [UUID: Bool]
    
    // Stats
    var itemsProcessedToday: Int
    var itemsProcessedWeek: Int
    var itemsProcessedMonth: Int
    var avgResponseTime: TimeInterval
    var slaComplianceRate: Double
    var aiAcceptanceRate: Double
    var escalationRate: Double
}
```

### Sender.swift & PersonGraph.swift

```swift
import Foundation

enum SenderListType: String, Codable, CaseIterable {
    case unknown
    case whitelist
    case blacklist
    case privateList
}

struct Sender: Identifiable, Hashable, Codable {
    let id: UUID
    let name: String
    let email: String
    let organization: String?
    let avatarURL: URL?
    var listType: SenderListType
    let isVerifiedDomain: Bool
    let aiContext: String?
}

struct PersonGraph: Identifiable, Codable {
    let id: UUID
    let senderId: UUID
    
    // VIP Status
    var isVIP: Bool
    var vipNotes: String?
    
    // Interaction History
    var totalInteractions: Int
    var lastInteractionDate: Date?
    var interactionTrend: InteractionTrend
    
    // Associations
    var associatedTopics: [UUID]
    var associatedProcesses: [UUID]
    
    // Relationship
    var relationshipNotes: String?
    var relationshipType: RelationshipType?
    
    // Response Patterns (for internal contacts)
    var avgResponseTime: TimeInterval?
    var responseRate: Double?
    
    // Audit
    var lastEditedBy: UUID?
    var lastEditedAt: Date?
    
    enum InteractionTrend: String, Codable {
        case increasing, stable, decreasing, new
    }
    
    enum RelationshipType: String, Codable {
        case portfolioFounder, boardMember, investor, lpContact
        case partner, vendor, media, government, personal, other
    }
}
```

### Email.swift & EmailThread.swift

```swift
import Foundation

struct Email: Identifiable, Hashable, Codable {
    let id: UUID
    let sender: Sender
    let recipients: [String]
    let subject: String
    let body: String
    let bodyPreview: String
    let timestamp: Date
    let attachments: [Attachment]
    let isHighlighted: Bool
}

struct Attachment: Identifiable, Hashable, Codable {
    let id: UUID
    let filename: String
    let fileType: String
    let fileSize: Int
    let previewURL: URL?
}

struct EmailThread: Identifiable, Hashable, Codable {
    let id: UUID
    let emails: [Email]
    let highlightedEmailId: UUID
    
    var highlightedEmail: Email? {
        emails.first { $0.id == highlightedEmailId }
    }
    
    var messageCount: Int { emails.count }
}
```

### AISuggestion.swift

```swift
import Foundation

enum ConfidenceLevel: String, Codable, CaseIterable {
    case high, medium, low
    
    var allowsQuickSwipe: Bool { self != .low }
    
    var percentage: Double {
        switch self {
        case .high: return 0.92
        case .medium: return 0.73
        case .low: return 0.45
        }
    }
}

enum ScreeningAction: String, Codable, CaseIterable {
    case allowOnce = "Allow once"
    case allowAlways = "Allow always"
    case markPrivate = "Private"
    case block = "Block"
}

struct AISuggestion: Codable {
    let screeningAction: ScreeningAction?
    let suggestedRoutes: [UUID]
    let reasoning: String
    let confidence: ConfidenceLevel
    let basedOnRuleId: UUID?
    let generatedNote: String?
}
```

### QueueItem.swift

```swift
import Foundation

struct QueueItem: Identifiable, Hashable, Codable {
    let id: UUID
    let executiveId: UUID
    let thread: EmailThread
    let sender: Sender
    let personGraph: PersonGraph?
    let aiSuggestion: AISuggestion
    let receivedAt: Date
    let slaDeadline: Date
    let viewingBy: UUID?
    
    var timeInQueue: TimeInterval {
        Date().timeIntervalSince(receivedAt)
    }
    
    var slaRemaining: TimeInterval {
        slaDeadline.timeIntervalSince(Date())
    }
    
    var isAtRisk: Bool { slaRemaining < 180 }
    var isOverdue: Bool { slaRemaining < 0 }
    var hasAttachments: Bool { 
        thread.highlightedEmail?.attachments.isEmpty == false 
    }
}
```

### TrackedItem.swift

```swift
import Foundation

enum TrackedItemType: String, Codable {
    case handoff
    case workflow
}

enum TrackedItemStatus: String, Codable, CaseIterable {
    case pending
    case opened
    case inProgress
    case draftPending
    case draftComplete
    case completed
    case slaBreach
}

struct TrackedItem: Identifiable, Codable {
    let id: UUID
    let type: TrackedItemType
    let originalItem: QueueItem
    let actionTaken: ScreeningAction?
    let routedTo: [UUID]
    let note: String?
    let routedAt: Date
    let routedBy: UUID
    var status: TrackedItemStatus
    var statusUpdatedAt: Date
    var currentOwner: UUID?
    
    // For workflows
    var workflowId: UUID?
    var currentStageId: UUID?
    
    var timeSinceRouted: TimeInterval {
        Date().timeIntervalSince(routedAt)
    }
}
```

### Route.swift

```swift
import Foundation

struct Route: Identifiable, Hashable, Codable {
    let id: UUID
    let name: String
    let description: String
    let destinations: [RouteDestination]
    let inclusionCriteria: String
    let exclusionCriteria: String?
    let iconName: String?
    let color: String?
    var isPending: Bool
    let createdBy: UUID?
    let approvedBy: UUID?
    
    // Type
    var triggersWorkflow: Bool
    var workflowId: UUID?
    
    // Auto-routing
    var autoRoutingEnabled: Bool
    var autoRoutingThreshold: Double
    
    // Performance
    var suggestionAccuracy: Double?
    var messagesPerMonth: Int?
    var messagesHandled: Int?
    var messagesMissed: Int?
}

struct RouteDestination: Identifiable, Hashable, Codable {
    let id: UUID
    let name: String
    let email: String
    let avatarURL: URL?
    let type: DestinationType
    
    enum DestinationType: String, Codable {
        case person, alias, queue
    }
}
```

### Workflow.swift & WorkflowStage.swift

```swift
import Foundation

struct Workflow: Identifiable, Codable {
    let id: UUID
    let name: String
    let description: String
    let stages: [WorkflowStage]
    let createdBy: UUID?
    let isActive: Bool
}

struct WorkflowStage: Identifiable, Codable {
    let id: UUID
    let name: String
    let order: Int
    let description: String?
    let assignees: [UUID]
    let assignmentLogic: AssignmentLogic
    let checklist: [ChecklistItem]
    let slaDuration: TimeInterval?
    
    enum AssignmentLogic: String, Codable {
        case roundRobin, leastBusy, specific, manual
    }
}

struct ChecklistItem: Identifiable, Codable {
    let id: UUID
    let title: String
    var isCompleted: Bool
    var completedBy: UUID?
    var completedAt: Date?
}

struct WorkflowInstance: Identifiable, Codable {
    let id: UUID
    let workflowId: UUID
    let trackedItemId: UUID
    var currentStageId: UUID
    var stageHistory: [StageTransition]
    var checklistProgress: [UUID: Bool]
    let startedAt: Date
    var completedAt: Date?
}

struct StageTransition: Codable {
    let fromStageId: UUID?
    let toStageId: UUID
    let transitionedAt: Date
    let transitionedBy: UUID?
    let note: String?
}
```

### Topic.swift

```swift
import Foundation

struct Topic: Identifiable, Codable {
    let id: UUID
    let name: String
    let definition: String
    let keywords: [String]
    
    // Effects
    var priorityBoost: PriorityLevel?
    var slaOverride: TimeInterval?
    var routingEffect: [UUID]?
    
    // Time bounds
    var expiresAt: Date?
    var isActive: Bool
    
    // Alerts
    var alertRecipients: [UUID]
    var alertChannels: [NotificationChannel]
    var alertThreshold: AlertThreshold
    
    // Confidentiality
    var confidentialityLevel: ConfidentialityLevel
    var visibleTo: [UUID]?
    
    // Metadata
    let createdBy: UUID
    let createdAt: Date
    var approvedBy: UUID?
    
    enum PriorityLevel: String, Codable {
        case critical, high, normal, low
    }
    
    enum AlertThreshold: String, Codable {
        case everyMatch, dailyDigest, highConfidenceOnly
    }
    
    enum ConfidentialityLevel: String, Codable {
        case open, restricted, confidential
    }
}

enum NotificationChannel: String, Codable, CaseIterable {
    case push, slack, text, email
}
```

### SLAConfig.swift

```swift
import Foundation

struct SLAConfig: Identifiable, Codable {
    let id: UUID
    let name: String
    let duration: TimeInterval
    let scope: SLAScope
    let scopeId: UUID?
    let createdBy: UUID?
    let isDefault: Bool
    
    enum SLAScope: String, Codable {
        case system, process, topic, sender
    }
}

// SLA resolution helper
struct SLAResolver {
    static func resolve(
        sender: Sender,
        matchingTopics: [Topic],
        route: Route?,
        configs: [SLAConfig]
    ) -> TimeInterval {
        // Shortest SLA wins
        var candidates: [TimeInterval] = []
        
        // Check sender-specific
        if let senderSLA = configs.first(where: { 
            $0.scope == .sender && $0.scopeId == sender.id 
        }) {
            candidates.append(senderSLA.duration)
        }
        
        // Check topic SLAs
        for topic in matchingTopics {
            if let topicSLA = topic.slaOverride {
                candidates.append(topicSLA)
            }
        }
        
        // Check route/process SLA
        if let route = route,
           let routeSLA = configs.first(where: { 
               $0.scope == .process && $0.scopeId == route.id 
           }) {
            candidates.append(routeSLA.duration)
        }
        
        // Fall back to system default
        if candidates.isEmpty,
           let defaultSLA = configs.first(where: { $0.isDefault }) {
            candidates.append(defaultSLA.duration)
        }
        
        return candidates.min() ?? 600 // 10 minutes fallback
    }
}
```

### Memory.swift

```swift
import Foundation

enum MemoryType: String, Codable, CaseIterable {
    case route, topic, person, digest, screening
}

struct Memory: Identifiable, Codable {
    let id: UUID
    let type: MemoryType
    let associatedId: UUID? // route, topic, or person ID
    let learnedAt: Date
    let description: String
    let sourceEmailId: UUID?
    
    // What AI suggested vs what human chose
    let aiSuggestion: AISuggestion?
    let humanAction: HumanAction
    
    // Feedback
    let explicitFeedback: String?
    let confidence: Double
    
    struct HumanAction: Codable {
        let screeningAction: ScreeningAction?
        let selectedRoutes: [UUID]
        let note: String?
    }
}
```

### DraftRequest.swift

```swift
import Foundation

enum DraftRequestStatus: String, Codable {
    case pending
    case draftReceived
    case needsAttribution
    case sentToExecutive
    case completed
}

struct DraftRequest: Identifiable, Codable {
    let id: UUID
    let originalItemId: UUID
    let originalThreadId: UUID
    let requestedBy: UUID
    let requestedAt: Date
    let drafter: UUID
    let drafterNote: String?
    let templateId: UUID?
    
    var status: DraftRequestStatus
    var draftReceivedAt: Date?
    var draftEmailId: UUID?
    var attributionConfirmedBy: UUID?
    var sentToExecutiveAt: Date?
    var executiveId: UUID
}
```

### AuditLogEntry.swift

```swift
import Foundation

enum AuditAction: String, Codable {
    case screened, routed, escalated, blocked
    case senderEnriched, routeCreated, routeEdited
    case topicCreated, topicEdited, slaCreated
    case autoRouted, draftRequested, draftCompleted
    case workflowProgressed, memoryCreated
}

struct AuditLogEntry: Identifiable, Codable {
    let id: UUID
    let action: AuditAction
    let performedBy: UUID
    let performedAt: Date
    let targetType: String // "queueItem", "sender", "route", etc.
    let targetId: UUID
    let details: [String: String]
    let executiveId: UUID?
}
```

---

## Navigation Implementation

### MainTabView.swift

```swift
import SwiftUI

struct MainTabView: View {
    @State private var selectedTab: Tab = .queue
    @State private var appViewModel = AppViewModel()
    
    enum Tab: String, CaseIterable {
        case queue, trackedItems, playbook, reports, settings
        
        var title: String {
            switch self {
            case .queue: return "Queue"
            case .trackedItems: return "Tracked"
            case .playbook: return "Playbook"
            case .reports: return "Reports"
            case .settings: return "Settings"
            }
        }
        
        var icon: String {
            switch self {
            case .queue: return "tray.full"
            case .trackedItems: return "paperplane"
            case .playbook: return "book"
            case .reports: return "chart.bar"
            case .settings: return "gearshape"
            }
        }
    }
    
    var body: some View {
        TabView(selection: $selectedTab) {
            ForEach(Tab.allCases, id: \.self) { tab in
                tabContent(for: tab)
                    .tabItem {
                        Label(tab.title, systemImage: tab.icon)
                    }
                    .tag(tab)
                    .badge(badgeCount(for: tab))
            }
        }
        .environment(appViewModel)
    }
    
    @ViewBuilder
    private func tabContent(for tab: Tab) -> some View {
        switch tab {
        case .queue:
            QueueView()
        case .trackedItems:
            TrackedItemsView()
        case .playbook:
            PlaybookView()
        case .reports:
            ReportsView()
        case .settings:
            SettingsView()
        }
    }
    
    private func badgeCount(for tab: Tab) -> Int {
        switch tab {
        case .queue: return appViewModel.totalQueueCount
        default: return 0
        }
    }
}
```

### PlaybookView.swift (Sub-navigation)

```swift
import SwiftUI

struct PlaybookView: View {
    @State private var selectedSection: PlaybookSection = .routes
    
    enum PlaybookSection: String, CaseIterable {
        case routes, topics, people, slas, memories
        
        var title: String { rawValue.capitalized }
        var icon: String {
            switch self {
            case .routes: return "arrow.triangle.branch"
            case .topics: return "tag"
            case .people: return "person.2"
            case .slas: return "clock"
            case .memories: return "brain"
            }
        }
    }
    
    var body: some View {
        NavigationStack {
            VStack(spacing: 0) {
                // Segmented picker for sections
                ScrollView(.horizontal, showsIndicators: false) {
                    HStack(spacing: 12) {
                        ForEach(PlaybookSection.allCases, id: \.self) { section in
                            SectionButton(
                                section: section,
                                isSelected: selectedSection == section
                            ) {
                                withAnimation { selectedSection = section }
                            }
                        }
                    }
                    .padding(.horizontal)
                }
                .padding(.vertical, 8)
                
                Divider()
                
                // Section content
                sectionContent
            }
            .navigationTitle("Playbook")
            .toolbar {
                ToolbarItem(placement: .topBarLeading) {
                    ExecutivePickerView()
                }
            }
        }
    }
    
    @ViewBuilder
    private var sectionContent: some View {
        switch selectedSection {
        case .routes: RoutesListView()
        case .topics: TopicsListView()
        case .people: PeopleListView()
        case .slas: SLAsListView()
        case .memories: MemoriesListView()
        }
    }
}
```

---

## Core View Components

### SwipeableCardView.swift

```swift
import SwiftUI

struct SwipeableCardView<Content: View>: View {
    let content: Content
    let confidence: ConfidenceLevel
    let onSwipeRight: () -> Void
    let onSwipeLeft: () -> Void
    let onTap: () -> Void
    
    @State private var offset: CGSize = .zero
    @State private var rotation: Double = 0
    @State private var showingBlockedTooltip = false
    
    private let swipeThreshold: CGFloat = 100
    
    var body: some View {
        content
            .offset(offset)
            .rotationEffect(.degrees(rotation))
            .overlay(alignment: .top) {
                if showingBlockedTooltip {
                    blockedTooltip
                }
            }
            .gesture(dragGesture)
            .onTapGesture { onTap() }
            .animation(.spring(response: 0.4, dampingFraction: 0.7), value: offset)
    }
    
    private var dragGesture: some Gesture {
        DragGesture()
            .onChanged { gesture in
                handleDragChange(gesture)
            }
            .onEnded { gesture in
                handleDragEnd(gesture)
            }
    }
    
    private func handleDragChange(_ gesture: DragGesture.Value) {
        // Block right swipe for low confidence
        if gesture.translation.width > 0 && !confidence.allowsQuickSwipe {
            offset = CGSize(width: gesture.translation.width * 0.3, height: 0)
            if !showingBlockedTooltip {
                HapticService.shared.playWarning()
                showingBlockedTooltip = true
            }
        } else {
            offset = gesture.translation
            rotation = Double(gesture.translation.width / 20)
            showingBlockedTooltip = false
        }
    }
    
    private func handleDragEnd(_ gesture: DragGesture.Value) {
        showingBlockedTooltip = false
        
        if gesture.translation.width > swipeThreshold && confidence.allowsQuickSwipe {
            // Swipe right - accept
            withAnimation(.easeOut(duration: 0.3)) {
                offset = CGSize(width: 500, height: 0)
            }
            HapticService.shared.playSuccess()
            SoundService.shared.playSwipeRight()
            onSwipeRight()
        } else if gesture.translation.width < -swipeThreshold {
            // Swipe left - send to inbox
            withAnimation(.easeOut(duration: 0.3)) {
                offset = CGSize(width: -500, height: 0)
            }
            HapticService.shared.playMedium()
            SoundService.shared.playSwipeLeft()
            onSwipeLeft()
        } else {
            // Bounce back
            withAnimation(.spring()) {
                offset = .zero
                rotation = 0
            }
        }
    }
    
    private var blockedTooltip: some View {
        Text("Tap to review first")
            .font(.caption)
            .fontWeight(.medium)
            .foregroundStyle(.white)
            .padding(.horizontal, 12)
            .padding(.vertical, 6)
            .background(Color.radixTomato)
            .clipShape(Capsule())
            .padding(.top, 8)
            .transition(.opacity.combined(with: .move(edge: .top)))
    }
}
```

### ConfidenceBadge.swift

```swift
import SwiftUI

struct ConfidenceBadge: View {
    let confidence: ConfidenceLevel
    
    var body: some View {
        HStack(spacing: 4) {
            Circle()
                .fill(color)
                .frame(width: 8, height: 8)
            
            Text(text)
                .font(.caption)
                .fontWeight(.medium)
                .foregroundStyle(color)
        }
        .padding(.horizontal, 8)
        .padding(.vertical, 4)
        .background(color.opacity(0.15))
        .clipShape(Capsule())
    }
    
    private var color: Color {
        switch confidence {
        case .high: return .radixGrass
        case .medium: return .radixAmber
        case .low: return .radixTomato
        }
    }
    
    private var text: String {
        switch confidence {
        case .high: return "High confidence"
        case .medium: return "Medium confidence"
        case .low: return "Review required"
        }
    }
}
```

### WorkflowProgressView.swift

```swift
import SwiftUI

struct WorkflowProgressView: View {
    let workflow: Workflow
    let instance: WorkflowInstance
    
    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            // Stage indicators
            HStack(spacing: 4) {
                ForEach(workflow.stages.sorted(by: { $0.order < $1.order })) { stage in
                    StageIndicator(
                        stage: stage,
                        status: stageStatus(for: stage),
                        isCurrent: stage.id == instance.currentStageId
                    )
                    
                    if stage.order < workflow.stages.count - 1 {
                        Rectangle()
                            .fill(connectorColor(after: stage))
                            .frame(height: 2)
                    }
                }
            }
            
            // Current stage info
            if let currentStage = workflow.stages.first(where: { $0.id == instance.currentStageId }) {
                VStack(alignment: .leading, spacing: 4) {
                    Text(currentStage.name)
                        .font(.headline)
                    
                    if !currentStage.checklist.isEmpty {
                        let completed = currentStage.checklist.filter { 
                            instance.checklistProgress[$0.id] == true 
                        }.count
                        Text("\(completed)/\(currentStage.checklist.count) items complete")
                            .font(.caption)
                            .foregroundStyle(.secondary)
                    }
                }
            }
        }
    }
    
    private func stageStatus(for stage: WorkflowStage) -> StageStatus {
        let currentOrder = workflow.stages.first { $0.id == instance.currentStageId }?.order ?? 0
        if stage.order < currentOrder { return .completed }
        if stage.id == instance.currentStageId { return .current }
        return .pending
    }
    
    private func connectorColor(after stage: WorkflowStage) -> Color {
        stageStatus(for: stage) == .completed ? .radixGrass : .radixGray6
    }
    
    enum StageStatus {
        case pending, current, completed
    }
}

struct StageIndicator: View {
    let stage: WorkflowStage
    let status: WorkflowProgressView.StageStatus
    let isCurrent: Bool
    
    var body: some View {
        Circle()
            .fill(fillColor)
            .frame(width: 24, height: 24)
            .overlay {
                if status == .completed {
                    Image(systemName: "checkmark")
                        .font(.caption2.bold())
                        .foregroundStyle(.white)
                } else {
                    Text("\(stage.order + 1)")
                        .font(.caption2.bold())
                        .foregroundStyle(textColor)
                }
            }
            .overlay {
                if isCurrent {
                    Circle()
                        .stroke(Color.radixBlue, lineWidth: 2)
                        .frame(width: 30, height: 30)
                }
            }
    }
    
    private var fillColor: Color {
        switch status {
        case .completed: return .radixGrass
        case .current: return .radixBlue
        case .pending: return .radixGray4
        }
    }
    
    private var textColor: Color {
        switch status {
        case .completed, .current: return .white
        case .pending: return .radixGray11
        }
    }
}
```

---

## State Management

### AppViewModel.swift

```swift
import SwiftUI
import Observation

@Observable
final class AppViewModel {
    // Services
    private let dataService = DataService.shared
    
    // State
    var currentUser: User?
    var executives: [Executive] = []
    var selectedExecutive: Executive?
    var isAuthenticated = false
    var isLoading = false
    
    // Computed
    var totalQueueCount: Int {
        if let selected = selectedExecutive {
            return selected.queueCount
        }
        return executives.reduce(0) { $0 + $1.queueCount }
    }
    
    var effectiveExecutiveIds: [UUID] {
        if let selected = selectedExecutive {
            return [selected.id]
        }
        return executives.map { $0.id }
    }
    
    // Actions
    func loadInitialData() async {
        isLoading = true
        defer { isLoading = false }
        
        currentUser = await dataService.getCurrentUser()
        executives = await dataService.getExecutives()
    }
    
    func selectExecutive(_ executive: Executive?) {
        selectedExecutive = executive
    }
}
```

### QueueViewModel.swift

```swift
import SwiftUI
import Observation

@Observable
final class QueueViewModel {
    private let dataService = DataService.shared
    
    // State
    var items: [QueueItem] = []
    var isLoading = false
    var currentIndex = 0
    
    // Undo
    private var pendingAction: PendingAction?
    var showUndoToast = false
    var undoMessage = ""
    
    // Computed
    var currentItem: QueueItem? {
        guard currentIndex < items.count else { return nil }
        return items[currentIndex]
    }
    
    var isEmpty: Bool { items.isEmpty }
    
    // Load
    func loadQueue(for executiveIds: [UUID]) async {
        isLoading = true
        defer { isLoading = false }
        
        items = await dataService.getQueueItems(executiveIds: executiveIds)
        items.sort { $0.slaRemaining < $1.slaRemaining }
        currentIndex = 0
    }
    
    // Actions
    func acceptSuggestion(for item: QueueItem) {
        storePendingAction(item: item, message: "Routed")
        advanceToNextCard()
    }
    
    func sendToInbox(for item: QueueItem, note: String?) {
        storePendingAction(item: item, message: "Sent to inbox", note: note)
        advanceToNextCard()
    }
    
    func undoLastAction() {
        guard let action = pendingAction else { return }
        
        // Cancel pending commit
        action.commitTask?.cancel()
        
        // Restore item
        items.insert(action.item, at: currentIndex)
        
        pendingAction = nil
        showUndoToast = false
    }
    
    // Private
    private func storePendingAction(item: QueueItem, message: String, note: String? = nil) {
        // Cancel any existing pending action
        pendingAction?.commitTask?.cancel()
        
        pendingAction = PendingAction(
            item: item,
            message: message,
            note: note,
            commitTask: scheduleCommit(item: item, note: note)
        )
        
        undoMessage = message
        showUndoToast = true
    }
    
    private func scheduleCommit(item: QueueItem, note: String?) -> Task<Void, Never> {
        Task {
            try? await Task.sleep(for: .seconds(30))
            guard !Task.isCancelled else { return }
            
            // Commit the action
            await dataService.commitAction(for: item, note: note)
            
            await MainActor.run {
                pendingAction = nil
                showUndoToast = false
            }
        }
    }
    
    private func advanceToNextCard() {
        if currentIndex < items.count {
            items.remove(at: currentIndex)
        }
    }
    
    private struct PendingAction {
        let item: QueueItem
        let message: String
        let note: String?
        let commitTask: Task<Void, Never>?
    }
}
```

---

## Services

### HapticService.swift

```swift
import UIKit
import CoreHaptics

final class HapticService {
    static let shared = HapticService()
    
    private var engine: CHHapticEngine?
    
    private init() {
        prepareHaptics()
    }
    
    private func prepareHaptics() {
        guard CHHapticEngine.capabilitiesForHardware().supportsHaptics else { return }
        
        do {
            engine = try CHHapticEngine()
            try engine?.start()
        } catch {
            print("Haptic engine failed: \(error)")
        }
    }
    
    func playSuccess() {
        UINotificationFeedbackGenerator().notificationOccurred(.success)
    }
    
    func playWarning() {
        UINotificationFeedbackGenerator().notificationOccurred(.warning)
    }
    
    func playError() {
        UINotificationFeedbackGenerator().notificationOccurred(.error)
    }
    
    func playLight() {
        UIImpactFeedbackGenerator(style: .light).impactOccurred()
    }
    
    func playMedium() {
        UIImpactFeedbackGenerator(style: .medium).impactOccurred()
    }
}
```

### SoundService.swift

```swift
import AVFoundation

final class SoundService {
    static let shared = SoundService()
    
    private var players: [String: AVAudioPlayer] = [:]
    var isEnabled = false // Default off
    
    private init() {
        loadSound("swipe_right")
        loadSound("swipe_left")
        loadSound("undo")
    }
    
    private func loadSound(_ name: String) {
        guard let url = Bundle.main.url(forResource: name, withExtension: "wav") else { return }
        
        do {
            let player = try AVAudioPlayer(contentsOf: url)
            player.prepareToPlay()
            players[name] = player
        } catch {
            print("Failed to load sound \(name): \(error)")
        }
    }
    
    func playSwipeRight() { play("swipe_right") }
    func playSwipeLeft() { play("swipe_left") }
    func playUndo() { play("undo") }
    
    private func play(_ name: String) {
        guard isEnabled else { return }
        players[name]?.play()
    }
}
```

### SpeechService.swift

```swift
import Speech
import AVFoundation

@Observable
final class SpeechService {
    static let shared = SpeechService()
    
    var isRecording = false
    var transcribedText = ""
    var isAuthorized = false
    
    private var recognitionRequest: SFSpeechAudioBufferRecognitionRequest?
    private var recognitionTask: SFSpeechRecognitionTask?
    private let audioEngine = AVAudioEngine()
    private let speechRecognizer = SFSpeechRecognizer(locale: Locale(identifier: "en-US"))
    
    func requestAuthorization() async -> Bool {
        await withCheckedContinuation { continuation in
            SFSpeechRecognizer.requestAuthorization { status in
                self.isAuthorized = status == .authorized
                continuation.resume(returning: self.isAuthorized)
            }
        }
    }
    
    func startRecording() throws {
        guard isAuthorized else { throw SpeechError.notAuthorized }
        
        // Cancel any ongoing task
        recognitionTask?.cancel()
        recognitionTask = nil
        
        // Configure audio session
        let audioSession = AVAudioSession.sharedInstance()
        try audioSession.setCategory(.record, mode: .measurement, options: .duckOthers)
        try audioSession.setActive(true, options: .notifyOthersOnDeactivation)
        
        // Create recognition request
        recognitionRequest = SFSpeechAudioBufferRecognitionRequest()
        guard let recognitionRequest = recognitionRequest else {
            throw SpeechError.requestFailed
        }
        
        recognitionRequest.shouldReportPartialResults = true
        
        // Start recognition
        recognitionTask = speechRecognizer?.recognitionTask(with: recognitionRequest) { result, error in
            if let result = result {
                self.transcribedText = result.bestTranscription.formattedString
            }
            
            if error != nil || result?.isFinal == true {
                self.stopRecording()
            }
        }
        
        // Configure audio input
        let inputNode = audioEngine.inputNode
        let recordingFormat = inputNode.outputFormat(forBus: 0)
        
        inputNode.installTap(onBus: 0, bufferSize: 1024, format: recordingFormat) { buffer, _ in
            self.recognitionRequest?.append(buffer)
        }
        
        audioEngine.prepare()
        try audioEngine.start()
        
        isRecording = true
    }
    
    func stopRecording() {
        audioEngine.stop()
        audioEngine.inputNode.removeTap(onBus: 0)
        recognitionRequest?.endAudio()
        recognitionRequest = nil
        recognitionTask = nil
        isRecording = false
    }
    
    enum SpeechError: Error {
        case notAuthorized
        case requestFailed
    }
}
```

---

## Widgets & Live Activity

### QueueCountWidget.swift

```swift
import WidgetKit
import SwiftUI

struct QueueCountWidget: Widget {
    let kind = "QueueCountWidget"
    
    var body: some WidgetConfiguration {
        StaticConfiguration(kind: kind, provider: QueueCountProvider()) { entry in
            QueueCountWidgetView(entry: entry)
        }
        .configurationDisplayName("Queue Count")
        .description("Shows items needing attention")
        .supportedFamilies([.systemSmall, .systemMedium, .accessoryCircular, .accessoryRectangular])
    }
}

struct QueueCountEntry: TimelineEntry {
    let date: Date
    let totalCount: Int
    let executives: [(name: String, count: Int)]
    let atRiskCount: Int
}

struct QueueCountProvider: TimelineProvider {
    func placeholder(in context: Context) -> QueueCountEntry {
        QueueCountEntry(date: .now, totalCount: 12, executives: [], atRiskCount: 2)
    }
    
    func getSnapshot(in context: Context, completion: @escaping (QueueCountEntry) -> Void) {
        completion(QueueCountEntry(
            date: .now,
            totalCount: 12,
            executives: [("Joe Lonsdale", 8), ("Kevin Niechen", 4)],
            atRiskCount: 2
        ))
    }
    
    func getTimeline(in context: Context, completion: @escaping (Timeline<QueueCountEntry>) -> Void) {
        let entry = QueueCountEntry(
            date: .now,
            totalCount: 12,
            executives: [("Joe Lonsdale", 8), ("Kevin Niechen", 4)],
            atRiskCount: 2
        )
        let timeline = Timeline(entries: [entry], policy: .after(.now.addingTimeInterval(300)))
        completion(timeline)
    }
}

struct QueueCountWidgetView: View {
    let entry: QueueCountEntry
    @Environment(\.widgetFamily) var family
    
    var body: some View {
        switch family {
        case .systemSmall:
            smallView
        case .systemMedium:
            mediumView
        case .accessoryCircular:
            circularView
        case .accessoryRectangular:
            rectangularView
        default:
            smallView
        }
    }
    
    private var smallView: some View {
        VStack {
            Text("\(entry.totalCount)")
                .font(.system(size: 48, weight: .bold, design: .rounded))
            Text("items")
                .font(.caption)
                .foregroundStyle(.secondary)
            if entry.atRiskCount > 0 {
                Text("\(entry.atRiskCount) at risk")
                    .font(.caption2)
                    .foregroundStyle(.red)
            }
        }
        .containerBackground(.fill.tertiary, for: .widget)
    }
    
    private var mediumView: some View {
        HStack {
            VStack(alignment: .leading) {
                Text("\(entry.totalCount)")
                    .font(.system(size: 36, weight: .bold, design: .rounded))
                Text("items in queue")
                    .font(.caption)
                    .foregroundStyle(.secondary)
            }
            
            Spacer()
            
            VStack(alignment: .trailing, spacing: 4) {
                ForEach(entry.executives.prefix(3), id: \.name) { exec in
                    HStack {
                        Text(exec.name)
                            .font(.caption)
                        Text("\(exec.count)")
                            .font(.caption.bold())
                    }
                }
            }
        }
        .padding()
        .containerBackground(.fill.tertiary, for: .widget)
    }
    
    private var circularView: some View {
        ZStack {
            AccessoryWidgetBackground()
            Text("\(entry.totalCount)")
                .font(.system(.title, design: .rounded).bold())
        }
    }
    
    private var rectangularView: some View {
        HStack {
            VStack(alignment: .leading) {
                Text("\(entry.totalCount) items")
                    .font(.headline)
                if entry.atRiskCount > 0 {
                    Text("\(entry.atRiskCount) at risk")
                        .font(.caption)
                        .foregroundStyle(.red)
                }
            }
            Spacer()
        }
    }
}
```

### SLALiveActivity.swift

```swift
import ActivityKit
import SwiftUI

struct SLAActivityAttributes: ActivityAttributes {
    public struct ContentState: Codable, Hashable {
        var itemCount: Int
        var oldestItemMinutes: Int
        var executiveName: String
    }
    
    var slaMinutes: Int = 10
}

struct SLALiveActivityView: View {
    let context: ActivityViewContext<SLAActivityAttributes>
    
    var body: some View {
        HStack {
            VStack(alignment: .leading, spacing: 2) {
                Text("\(context.state.itemCount) items")
                    .font(.headline)
                Text(context.state.executiveName)
                    .font(.caption)
                    .foregroundStyle(.secondary)
            }
            
            Spacer()
            
            VStack(alignment: .trailing, spacing: 2) {
                let remaining = context.attributes.slaMinutes - context.state.oldestItemMinutes
                Text("\(remaining)m")
                    .font(.title)
                    .fontWeight(.bold)
                    .foregroundStyle(remaining < 3 ? .red : .primary)
                Text("until SLA")
                    .font(.caption2)
                    .foregroundStyle(.secondary)
            }
        }
        .padding()
    }
}
```

---

## Testing Strategy

### Unit Tests

| Area | Focus |
|------|-------|
| Models | Codable, computed properties, SLA resolution |
| ViewModels | State transitions, undo logic |
| Services | Data operations, SLA calculations |
| SLAResolver | Hierarchy logic, shortest-wins |

### UI Tests

| Flow | Test Cases |
|------|------------|
| Triage | Swipe right (high/low confidence), swipe left, tap to detail |
| Detail | Thread nav, attachment preview, multi-route selection |
| Undo | Undo within window, timeout behavior |
| Navigation | Tab switching, executive picker, playbook sub-nav |

### Accessibility Tests

- VoiceOver navigation
- Dynamic Type at all sizes
- Reduce Motion enabled
- High contrast mode

---

## Next Steps

1. **Create Xcode project** with iOS 17 target
2. **Implement Models** (all structs/enums)
3. **Build DataService** with dummy data
4. **Create MainTabView** shell
5. **Build QueueView** and SwipeableCardView
6. **Continue through phases...**

Refer to `docs/DUMMY_DATA.md` for complete sample data specification.

