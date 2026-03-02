# Project Constitution — TaskFlow Mobile

*Generated with `/speckit.constitution`*

---

## Project Overview

**What are we building?**
TaskFlow is a B2B mobile task management app for small teams (5–50 people). It lets teams create, assign, and track tasks with real-time collaboration features. The app is the primary tool teams use throughout their workday, so reliability and performance are critical.

**Who are the primary users?**
- Individual contributors who manage and complete tasks
- Team leads who assign work and track progress
- Admins who configure team settings and permissions

---

## Platform Constraints

**What platforms and environments must this support?**
iOS 16+ and Android 12+. The app is mobile-only — no web version.

**What must work offline?**
Core read flows must work offline: viewing task lists, reading task details, reading comments. Write operations (creating tasks, posting comments) queue locally and sync when connectivity returns.

**What performance requirements are non-negotiable?**
- App launch to interactive: under 2 seconds on a 3-year-old device
- List scrolling: 60fps minimum, no jank
- Sync on reconnect: complete within 5 seconds for up to 500 queued operations

---

## Security and Compliance

**What compliance requirements apply?**
GDPR. All EU user data must be stored on EU-region servers and deletable on request.

**What data must never leave the device or cross certain boundaries?**
Task content and comments are end-to-end encrypted in transit. User authentication tokens are stored in the device secure enclave (iOS Keychain / Android Keystore) — never in AsyncStorage.

**What third-party SDKs or services are prohibited?**
No Google Analytics, Firebase Analytics, Mixpanel, or any behavioral analytics SDKs. No crash reporters that send stack traces to third parties (use on-device logging only). No third-party push notification services — Apple APNs and Google FCM only, routed through our own server.

---

## Architecture Decisions

**What is the primary tech stack?**
React Native 0.73+ with TypeScript (strict mode). Redux Toolkit for state management. React Query for server state and caching. SQLite (via expo-sqlite) for local persistence.

**What architectural patterns must be followed?**
- All API calls go through a service layer (`src/services/`). No direct `fetch` or `axios` calls from components or Redux slices.
- All local database access goes through a repository layer (`src/repositories/`). No direct SQL from outside the repository.
- Offline queue operations are modeled as commands (Command pattern) — each queued action is a serializable object stored in SQLite.

**What patterns are explicitly forbidden?**
- No class components
- No `any` types in TypeScript
- No inline styles — use StyleSheet.create() or the design token system
- No direct mutation of Redux state outside of slice reducers
- No `useEffect` for data fetching — use React Query hooks

---

## Code Style

**What is the formatting and linting standard?**
Prettier (2-space indentation, single quotes, trailing commas). ESLint with `@typescript-eslint/recommended` and `react-native/all`. Both enforced via Husky pre-commit hook. No commits with lint errors.

**What testing approach is required?**
- All business logic in services and repositories must have unit tests (Jest)
- All Redux slices must have unit tests covering reducers and selectors
- All user-facing flows must have integration tests (React Native Testing Library)
- No minimum coverage percentage — but reviewers will flag untested business logic

**What documentation is required?**
All exported functions and components must have JSDoc comments describing parameters, return values, and behavior. No inline comments unless the logic is genuinely non-obvious.

---

## Team Conventions

**What is the branching strategy?**
Feature branches off `main`. Branch names follow `feature/<ticket-id>-short-description`. Squash-merged via PR — no merge commits on main.

**What does a PR require before merging?**
1 approval from a team member, all CI checks passing (lint, typecheck, tests), PR description filled out with "What changed" and "How to test".

**What naming conventions apply?**
Conventional Commits: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`. PascalCase for React components and TypeScript types. camelCase for variables, functions, and filenames. kebab-case for directories.
