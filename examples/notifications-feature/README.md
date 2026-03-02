# Example: Add In-App Notifications

This example shows what a complete Phase 1 spec looks like for a realistic PM feature. It covers all four spec-kit outputs: constitution, spec, plan, and tasks.

**Scenario:** A B2B mobile task management app (React Native + TypeScript) needs in-app notifications so users know when teammates comment on their tasks.

---

## How to Use This Example

1. **Read through each file** to understand what the output of each spec-kit step looks like when done well
2. **Notice the specificity** — acceptance criteria are testable, out-of-scope items are explicit, tasks are ordered with dependencies noted
3. **Copy the structure** into your own spec files, replacing the notifications content with your feature

---

## Files in This Example

| File | spec-kit Step | Contents |
|------|--------------|----------|
| [`constitution.md`](constitution.md) | `/speckit.constitution` | Platform constraints, security rules, architecture decisions for the app |
| [`spec.md`](spec.md) | `/speckit.specify` | User stories, acceptance criteria, out-of-scope for notifications |
| [`plan.md`](plan.md) | `/speckit.plan` | Architecture decision, component breakdown, data flow |
| [`tasks.md`](tasks.md) | `/speckit.tasks` | 5 ordered tasks ready for handoff to `superpowers:writing-plans` |

---

## Key Things to Notice

- **The constitution is written once** and applies to all features on the project, not just notifications
- **Out-of-scope items in the spec** are explicit: "no push notifications", "no email notifications" — this keeps Claude focused
- **Acceptance criteria are testable**: "when a teammate posts a comment, the badge count increments by 1" — not "notifications work correctly"
- **Tasks in tasks.md are product-level**, not engineering-level — they describe *what* to build, not *how*. `superpowers:writing-plans` handles the translation to code
