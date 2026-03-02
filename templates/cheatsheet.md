# PM Flow Cheatsheet

*All 7 commands. Bookmark this page or print it.*

---

## Phase 1 — Specification (spec-kit)

All commands are typed as messages inside a Claude Code session.

| Command | When to use | What Claude produces |
|---------|-------------|----------------------|
| `/speckit.constitution` | Once per project, before any feature work | Governing principles: platform constraints, security rules, architecture decisions, conventions |
| `/speckit.specify` | Start of every new feature | User stories, acceptance criteria, out-of-scope list |
| `/speckit.plan` | After spec is approved | Architecture decision, component breakdown, data flow, risks |
| `/speckit.tasks` | After plan is approved | Ordered, numbered task list ready for handoff |

---

## The Handoff (required)

After `/speckit.tasks`, tell Claude:

> "Here are the tasks from spec-kit. Use `superpowers:writing-plans` to turn these into a detailed implementation plan."

Then paste the task list. Do not skip this step.

---

## Phase 2 — Implementation (superpowers)

| Command | When to use | What Claude does |
|---------|-------------|------------------|
| `superpowers:writing-plans` | With spec-kit tasks as context | Translates tasks into code-level plan: exact files, complete code, TDD steps, commit messages. Saves to `docs/plans/` |
| `superpowers:subagent-driven-development` | After plan is saved | Executes plan task by task. Pauses between tasks for your review. Runs spec + code quality review per task |
| `superpowers:finishing-a-development-branch` | After all tasks pass review | Presents options: merge locally, open PR, keep branch, or discard |

---

## Rules to Remember

1. **Always specify before planning.** Run `/speckit.specify` before `/speckit.plan`.
2. **Always plan before tasks.** Run `/speckit.plan` before `/speckit.tasks`.
3. **Always translate before building.** Run `superpowers:writing-plans` before `subagent-driven-development`.
4. **Stay in the loop.** `subagent-driven-development` pauses between tasks. Use those checkpoints.
5. **Spec is the source of truth.** Claude's reviewer will check implementation against your spec — so make the spec precise.

---

## The Full Flow in One Line

`/speckit.constitution` → `/speckit.specify` → `/speckit.plan` → `/speckit.tasks` → *handoff* → `superpowers:writing-plans` → `superpowers:subagent-driven-development` → `superpowers:finishing-a-development-branch`
