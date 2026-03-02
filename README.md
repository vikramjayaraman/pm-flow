# PM Flow: Spec-Driven Development with Claude Code

> A structured workflow for product managers who want to ship ideas with AI — specified, reviewed, and done right.

## Table of Contents

1. [What This Is](#what-this-is)
2. [Prerequisites](#prerequisites)
3. [Setup](#setup)
4. [Workflow at a Glance](#workflow-at-a-glance)
5. [Phase 1 — Specification (spec-kit)](#phase-1--specification-spec-kit)
   - [Step 1: Constitution](#step-1-constitution)
   - [Step 2: Specify](#step-2-specify)
   - [Step 3: Plan](#step-3-plan)
   - [Step 4: Tasks](#step-4-tasks)
6. [Phase 2 — Implementation (superpowers)](#phase-2--implementation-superpowers)
   - [Step 5: Writing Plans](#step-5-writing-plans)
   - [Step 6: Subagent-Driven Development](#step-6-subagent-driven-development)
   - [Step 7: Finishing](#step-7-finishing)
7. [The Handoff Between Phases](#the-handoff-between-phases)
8. [Tips for PMs](#tips-for-pms)
9. [Templates](#templates)
10. [Example Walkthrough](#example-walkthrough)

---

## What This Is

PM Flow is a workflow for product managers who use Claude Code to build features. It combines two tools:

- **spec-kit** — a structured way to define *what* you're building before any code gets written
- **superpowers** — a Claude Code plugin that ensures Claude builds it *correctly*, with review gates at every step

Without this workflow, AI-assisted development tends to drift: unclear requirements lead to the wrong thing being built, and unreviewed code leads to bugs and shortcuts. PM Flow solves both.

You write the spec. Claude builds to it. Every task gets reviewed against what you specified.

---

## Prerequisites

You need three things before starting:

1. **Claude Code** — the AI coding tool from Anthropic ([install guide](https://docs.anthropic.com/claude-code))
2. **spec-kit** — the specification framework (installed via `uv`)
3. **superpowers** — a Claude Code plugin that adds disciplined execution

---

## Setup

### 1. Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

Then authenticate:

```bash
claude
```

Follow the prompts to connect your Anthropic account.

### 2. Install spec-kit

```bash
# Install uv (lightweight Python package manager)
# macOS:
brew install uv
# Linux:
# curl -LsSf https://astral.sh/uv/install.sh | sh

# Install spec-kit
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
```

Verify:

```bash
specify --version
```

### 3. Enable superpowers in Claude Code

Open `~/.claude/settings.json` in any text editor. If the file does not exist, create it. Add superpowers to `enabledPlugins`:

```json
{
  "enabledPlugins": {
    "superpowers@claude-plugins-official": true
  }
}
```

Save the file and restart Claude Code. Superpowers downloads automatically on first launch.

### 4. Initialize spec-kit in your project

Run this once per project from the project root:

```bash
specify init <project-name> --ai claude
```

---

## Workflow at a Glance

| Step | Command | Tool | Output |
|------|---------|------|--------|
| 1 | `/speckit.constitution` | spec-kit | Governing principles doc |
| 2 | `/speckit.specify` | spec-kit | Requirements + acceptance criteria |
| 3 | `/speckit.plan` | spec-kit | Architecture + approach |
| 4 | `/speckit.tasks` | spec-kit | Ordered task list |
| ↓ | *Handoff — copy tasks to superpowers* | — | — |
| 5 | `superpowers:writing-plans` | superpowers | Code-level plan with TDD steps |
| 6 | `superpowers:subagent-driven-development` | superpowers | Implemented + reviewed code |
| 7 | `superpowers:finishing-a-development-branch` | superpowers | Merged / PR / released |

**The split:** spec-kit ensures the *right thing* is being built. superpowers ensures it is *built correctly*.

---

## Phase 1 — Specification (spec-kit)

All spec-kit commands are typed as messages inside an active Claude Code session. Open your project in Claude Code and type the command.

### Step 1: Constitution

**Command:** `/speckit.constitution`

**What it does:** Establishes the non-negotiable rules for your project — constraints, architecture decisions, team conventions. Run this once per project before any feature work begins.

**What Claude produces:**
- Platform and security constraints
- Performance requirements
- Code style and architecture decisions that apply to all features
- Team conventions

**When to use:** Once at project start, or when kicking off a major new workstream.

**Example — after running the command, tell Claude:**
> "This is a mobile-first B2B SaaS app. It must support offline mode, cannot use third-party analytics SDKs, and all user data must stay on-device."

---

### Step 2: Specify

**Command:** `/speckit.specify`

**What it does:** Takes your feature description in plain language and structures it into formal requirements.

**What Claude produces:**
- User stories: `As a [user], I want to [action] so that [outcome]`
- Acceptance criteria (a testable checklist)
- Explicit out-of-scope boundaries

**When to use:** At the start of every new feature or significant change.

**Example — after running the command, tell Claude:**
> "Users need to receive in-app notifications when a teammate comments on their task. Notifications should appear as a badge on the bell icon and show in a dropdown list. No push notifications — in-app only."

---

### Step 3: Plan

**Command:** `/speckit.plan`

**What it does:** Defines the technical approach before any code is written. Claude reads your spec and proposes how to build it.

**What Claude produces:**
- Architecture decision (which approach, and why)
- Component and module breakdown
- Data flow description
- Dependencies and risks

**When to use:** After your specification is approved, before breaking into tasks.

> **PM tip:** Read the plan carefully. If something sounds wrong — wrong architecture, missing edge case, approach you disagree with — revise the spec now. Changing requirements at this stage costs nothing. Changing built code costs a lot.

---

### Step 4: Tasks

**Command:** `/speckit.tasks`

**What it does:** Breaks the approved plan into an ordered, executable task list.

**What Claude produces:**
- Numbered task list derived from the plan
- Each task scoped to one logical unit of work
- Dependencies between tasks noted

**When to use:** After the plan is approved. This output is the input to the superpowers handoff.

---

## Phase 2 — Implementation (superpowers)

## The Handoff Between Phases

After `/speckit.tasks` produces the task list, copy it and provide it as context when starting `superpowers:writing-plans`:

> "Here are the tasks from spec-kit. Use `superpowers:writing-plans` to turn these into a detailed implementation plan."
>
> [paste your task list here]

**This step is required.** The spec-kit task list is product-level. `superpowers:writing-plans` translates it into engineering-level steps — exact files, code, test commands, commit messages. Do not skip this translation step.

---

### Step 5: Writing Plans

**Command:** `superpowers:writing-plans`

**What it does:** Transforms the spec-kit task list into a code-level implementation plan.

**What it adds on top of spec-kit tasks:**
- Exact file paths to create or modify
- Complete code for every step (no vague placeholders)
- TDD steps: write failing test → run it → write implementation → run again → commit
- Verification commands with expected output
- Commit message for each task

**Saved to:** `docs/plans/YYYY-MM-DD-<feature-name>.md` in your project

---

### Step 6: Subagent-Driven Development

**Command:** `superpowers:subagent-driven-development`

**What it does:** Executes the implementation plan task by task, with quality gates at every step.

**How it works:**
- Dispatches a fresh subagent per task (no context pollution between tasks)
- After each task: spec compliance review → code quality review
- Fixes any issues before moving to the next task
- Pauses between tasks so you can review and course-correct

**Quality gates per task:**
1. Implementer subagent builds the task and self-reviews
2. Spec reviewer confirms nothing is missing or added beyond the spec
3. Code quality reviewer checks for bugs, security issues, and correctness

> **PM tip:** You stay in the loop between tasks. If something looks wrong, say so before the next task runs. It is far easier to adjust at a checkpoint than after the full feature is built.

---

### Step 7: Finishing

**Command:** `superpowers:finishing-a-development-branch`

**What it does:** Completes the development cycle once all tasks pass review.

**Options presented:**
1. Merge locally — choose this if you are working alone and don't need a review
2. Push and open a Pull Request — choose this if your team reviews code before merging
3. Keep the branch as-is — choose this if you want to continue working before merging
4. Discard the branch — choose this to abandon the work

---

## Tips for PMs

- **Don't skip the handoff step.** Feeding spec-kit tasks directly to `subagent-driven-development` bypasses the engineering translation layer. Always go through `superpowers:writing-plans` first.

- **The constitution is a one-time investment.** A solid constitution prevents architectural drift across all future features. Spend time on it once; save time on every feature after.

- **Spec review is built in.** `superpowers:subagent-driven-development` checks implementation against your spec-kit requirements — not just code quality. The spec you wrote in Phase 1 is the source of truth throughout execution.

- **Iterate on the spec before the plan.** Requirements are cheap to change. Built features are expensive to change. Use `/speckit.specify` and `/speckit.plan` iteratively until you are confident before moving to `superpowers:writing-plans`.

- **You don't need to understand the code.** You need to understand the spec. Your job is to make sure what Claude builds matches what you intended. The quality gates handle the rest.

---

## Templates

Ready-to-use starting points in the [`/templates`](templates/) folder:

| File | Purpose |
|------|---------|
| [`constitution-template.md`](templates/constitution-template.md) | Fill-in-the-blank constitution with guiding questions per section |
| [`specify-template.md`](templates/specify-template.md) | Pre-structured spec with user story and acceptance criteria format |
| [`cheatsheet.md`](templates/cheatsheet.md) | All 7 commands on one page — print or bookmark this |

---

## Example Walkthrough

See the full workflow applied to a realistic PM scenario:

**[examples/notifications-feature/](examples/notifications-feature/)** — "Add In-App Notifications"

This example includes completed constitution, spec, plan, and task list for a typical feature. Use it as a reference for what each phase's output should look like.
