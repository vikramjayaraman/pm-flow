# Project Constitution

*Use `/speckit.constitution` in Claude Code to have Claude help you fill this in interactively. Or fill it in manually using the prompts below.*

*Run this once per project, before any feature work begins.*

---

## Project Overview

**What are we building?**
<!-- One paragraph describing the product and its purpose -->

**Who are the primary users?**
<!-- User types or personas this product serves -->

---

## Platform Constraints

**What platforms and environments must this support?**
<!-- e.g., iOS 16+, Android 12+, Chrome/Firefox/Safari, Node.js 20+, Windows/Mac/Linux -->

**What must work offline?**
<!-- e.g., "Core read flows work offline", "Full offline support required", or "Online only" -->

**What performance requirements are non-negotiable?**
<!-- e.g., "Page load under 2 seconds on 3G", "API responses under 500ms at p95" -->

---

## Security and Compliance

**What compliance requirements apply?**
<!-- e.g., GDPR, HIPAA, SOC 2 Type II, CCPA, PCI-DSS -->

**What data must never leave the device or cross certain boundaries?**
<!-- e.g., "All PII stays on-device", "No health data sent to third parties" -->

**What third-party SDKs or services are prohibited?**
<!-- e.g., "No Google Analytics", "No third-party crash reporters", "No Firebase" -->

---

## Architecture Decisions

**What is the primary tech stack?**
<!-- e.g., React Native + TypeScript + Supabase, Next.js + Prisma + PostgreSQL -->

**What architectural patterns must be followed?**
<!-- e.g., "All API calls go through a service layer", "No direct database access from UI components", "Event-driven for all async operations" -->

**What patterns are explicitly forbidden?**
<!-- e.g., "No class components in React", "No inline styles", "No `any` types in TypeScript", "No global state outside of the store" -->

---

## Code Style

**What is the formatting and linting standard?**
<!-- e.g., "Prettier with 2-space indentation, ESLint with Airbnb rules, enforced via pre-commit hook" -->

**What testing approach is required?**
<!-- e.g., "All business logic must have unit tests", "E2E tests for all critical user flows", "Minimum 80% coverage" -->

**What documentation is required?**
<!-- e.g., "All public functions must have JSDoc comments", "API endpoints documented in OpenAPI spec" -->

---

## Team Conventions

**What is the branching strategy?**
<!-- e.g., "Feature branches off main, squash-merged via PR", "Trunk-based development" -->

**What does a PR require before merging?**
<!-- e.g., "1 reviewer approval, all tests passing, no lint errors, PR description complete" -->

**What naming conventions apply?**
<!-- e.g., "Conventional Commits format (feat/fix/chore)", "kebab-case filenames", "PascalCase components" -->
