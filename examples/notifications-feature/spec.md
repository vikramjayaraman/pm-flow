# Feature Specification — In-App Notifications

*Generated with `/speckit.specify`*

---

## Feature Name

In-App Notifications

---

## Problem Statement

**What problem are we solving?**
Team members miss important activity on their tasks because there is no in-app signal when something changes. A teammate can comment on a task, and the assignee has no way of knowing without manually checking every task they own.

**Who experiences this problem?**
All users, but most acutely individual contributors who own multiple tasks across different projects. In user interviews, 7 of 10 participants said they discovered comments "too late" after manually checking a task they hadn't opened in a while.

**What does the user do today without this feature?**
Users rely on external channels (Slack, email) to notify teammates about task activity. This fragments communication and forces context-switching out of the app.

---

## User Stories

1. As a **task assignee**, I want to **see a badge on the notifications icon when a teammate comments on my task** so that **I know there is new activity without having to check each task manually**.

2. As a **task assignee**, I want to **open a notification panel and see a list of recent activity** so that **I can quickly understand what happened and navigate to the relevant task**.

3. As a **task assignee**, I want to **mark individual notifications as read** so that **the badge count accurately reflects only unread items**.

4. As a **task assignee**, I want to **mark all notifications as read at once** so that **I can clear the badge without reading each notification individually**.

---

## Acceptance Criteria

- [ ] When a teammate posts a comment on a task I own or am mentioned in, a notification is created for me and the unread badge count on the bell icon increments by 1
- [ ] When I tap the bell icon, a panel slides up from the bottom showing my notifications in reverse chronological order (newest first)
- [ ] Each notification shows: who acted, what they did ("commented on"), the task name, and the relative timestamp (e.g., "2 minutes ago")
- [ ] Unread notifications are visually distinct from read ones (e.g., bold text or a colored indicator)
- [ ] When I tap a notification, I am navigated to the relevant task and the notification is marked as read
- [ ] When I tap "Mark all as read", all notifications are marked as read and the badge disappears
- [ ] The badge shows the count of unread notifications, capped at 99+ for counts above 99
- [ ] Notifications persist across app restarts (stored locally)
- [ ] Notifications sync correctly after the app reconnects from offline mode

---

## Out of Scope

- This feature will **not** include push notifications (APNs/FCM) — in-app only
- This feature will **not** include email notifications
- This feature will **not** include notifications for events other than comments (no "task assigned", "task completed", "due date changed")
- This feature will **not** include notification preferences or settings
- This feature will **not** include the ability to reply to a comment from within the notification panel
- This feature will **not** include pagination for the notification list — show the 50 most recent notifications

---

## Edge Cases

- What happens when the user has zero notifications? Show an empty state: "No notifications yet. Activity from your tasks will appear here."
- What happens when there are more than 99 unread notifications? The badge shows "99+" instead of the exact count
- What happens when a notification references a task that has since been deleted? Show the notification with a "This task no longer exists" message in place of the task name; tapping it does nothing
- What happens when the user receives a notification while the notification panel is open? The panel updates in real time (new item appears at the top, badge updates)
- What happens when the app is offline and a notification would have been received? The notification is delivered and queued locally; it appears when connectivity returns

---

## Dependencies

- [ ] Comment system must be implemented (notifications are triggered by new comments)
- [ ] Local SQLite persistence layer must be in place (notifications stored locally)
- [ ] Event system must support subscribing to comment events
