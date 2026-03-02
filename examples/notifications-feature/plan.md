# Technical Plan — In-App Notifications

*Generated with `/speckit.plan`*

---

## Architecture Decision

**Approach chosen:** Local-first notification store with event subscription

Notifications are created locally when the app receives comment events (via the existing event system). They are persisted in SQLite through the repository layer and managed in Redux. The notification panel reads from Redux state.

**Why not server-driven notifications?**
The spec explicitly excludes push notifications, so there is no need for a server-side notification service. The existing event system already delivers comment events to active sessions. Local creation keeps the implementation simple and consistent with the app's offline-first architecture.

**Why not a separate notifications API?**
Adding a new API endpoint would require server changes, introduce latency, and create a sync dependency — all out of scope for this feature. The local-first approach delivers everything the spec requires with no new backend work.

---

## Component Breakdown

### Data Layer
- **NotificationRepository** (`src/repositories/notificationRepository.ts`) — CRUD operations against the `notifications` SQLite table
- **NotificationsSlice** (`src/store/notificationsSlice.ts`) — Redux slice managing notification state: list, unread count, loading state
- **useNotifications hook** (`src/hooks/useNotifications.ts`) — subscribes to comment events, dispatches to the slice, exposes state to UI

### UI Layer
- **NotificationBadge** (`src/components/NotificationBadge.tsx`) — Bell icon with unread count badge; rendered in the app header
- **NotificationPanel** (`src/components/NotificationPanel.tsx`) — Bottom sheet panel; lists notifications, "Mark all as read" button
- **NotificationItem** (`src/components/NotificationItem.tsx`) — Single notification row; shows actor, action, task name, timestamp; handles tap-to-navigate and mark-as-read

---

## Data Flow

1. User's teammate posts a comment on a task
2. Comment event is published to the app's event bus
3. `useNotifications` hook receives the event, creates a `Notification` object, dispatches `addNotification` to Redux
4. `NotificationsSlice` persists the notification via `NotificationRepository` and updates in-memory state
5. `NotificationBadge` re-renders with the new unread count
6. User taps the bell icon → `NotificationPanel` renders with the current notification list from Redux
7. User taps a notification → app navigates to the task, dispatches `markAsRead`, badge count decrements

---

## Notification Data Model

```typescript
interface Notification {
  id: string;           // UUID
  taskId: string;       // ID of the task with activity
  taskName: string;     // Snapshot of task name at notification time
  actorId: string;      // User who triggered the notification
  actorName: string;    // Snapshot of actor's display name
  action: 'commented';  // Extensible in the future
  createdAt: string;    // ISO 8601 timestamp
  readAt: string | null; // null = unread
}
```

---

## Dependencies and Risks

**Dependencies:**
- Existing event bus must expose a `comment:created` event type with `{ taskId, taskName, actorId, actorName }` payload
- Existing SQLite setup must support adding a `notifications` table via migration
- Navigation must support navigating to a task by `taskId`

**Risks:**
- If the event bus does not expose the required comment event, the event subscription approach needs adjustment. Mitigation: confirm event bus API before starting Task 1.
- Notification panel performance with many items: mitigated by the spec's 50-item limit.
