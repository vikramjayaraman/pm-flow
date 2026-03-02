# Task List — In-App Notifications

*Generated with `/speckit.tasks`*

*This task list is ready for handoff to `superpowers:writing-plans`. Copy this file's contents and provide it as context when invoking writing-plans.*

---

## Tasks

**Task 1: Create the notifications data layer**

Set up the SQLite table and repository for storing and querying notifications.

- Add a `notifications` table migration to the database schema
- Implement `NotificationRepository` with methods: `create`, `findAll` (limited to 50, newest first), `markAsRead`, `markAllAsRead`, `getUnreadCount`
- Write unit tests for all repository methods

*Depends on:* Nothing (can start immediately)

---

**Task 2: Create the notifications Redux slice**

Manage notification state in Redux, backed by the repository.

- Create `notificationsSlice` with state shape: `{ items: Notification[], unreadCount: number, isLoading: boolean }`
- Implement async thunks: `loadNotifications`, `addNotification`, `markNotificationAsRead`, `markAllNotificationsAsRead`
- Each thunk persists via `NotificationRepository` and updates Redux state
- Write unit tests for all reducers and thunks

*Depends on:* Task 1 (repository must exist)

---

**Task 3: Subscribe to comment events and create notifications**

Wire the event bus to notification creation.

- Create `useNotifications` hook that subscribes to `comment:created` events on mount
- On each event, dispatch `addNotification` with the event payload mapped to the `Notification` shape
- Expose `{ notifications, unreadCount }` from the hook
- Write unit tests for the hook (mock event bus and Redux store)

*Depends on:* Task 2 (slice must exist)

---

**Task 4: Build the NotificationBadge UI component**

Bell icon with unread count badge for the app header.

- Build `NotificationBadge` component: bell icon, badge showing unread count (capped at 99+), tap handler
- Reads `unreadCount` from Redux via `useNotifications`
- Add to the app header (right side)
- Write component tests: renders badge with correct count, shows "99+" when count > 99, no badge when count is 0

*Depends on:* Task 3 (hook must expose unreadCount)

---

**Task 5: Build the NotificationPanel and NotificationItem UI components**

The panel that slides up when the bell is tapped.

- Build `NotificationItem`: shows actor name, "commented on", task name, relative timestamp; visual distinction between read/unread; tap navigates to task and marks as read
- Build `NotificationPanel`: bottom sheet containing a list of `NotificationItem` components, "Mark all as read" button, empty state ("No notifications yet. Activity from your tasks will appear here.")
- Wire "Mark all as read" button to `markAllNotificationsAsRead` thunk
- Wire bell icon tap (from Task 4) to open `NotificationPanel`
- Write component tests: list renders correctly, empty state shows when no notifications, "Mark all as read" calls the correct action, tapping an item navigates and marks as read

*Depends on:* Task 4 (badge must be in place; panel opens from bell tap)

---

## Handoff Note

When passing these tasks to `superpowers:writing-plans`, include the technical plan (`plan.md`) as additional context so the implementer has the full architecture picture, including the data model and component file paths.
