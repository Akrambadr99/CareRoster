# CareRoster

Shift coverage with persistent queue context and credential revalidation.

**React · TypeScript · Vite** · [Open the independent demo](https://akrambadr99.github.io/CareRoster/) · Sample data only

![Keep the staffing queue in view, desktop](docs/frontend/1360.png)

[Tablet capture](docs/frontend/820.png) · [Mobile capture](docs/frontend/390.png)

## Keep the staffing queue in view

Open Review shifts. Select a record and search for an impossible value. Clear the search and inspect the selection. Check credentials from the dashboard.

## My earlier contribution

I separated filtered matches from the complete shift queue and exposed approvals requiring another credential check. A search with no matches leaves the broader queue available. See 40893bd · 43d2696 in the repository history.

## Interface improvements

Shift review becomes the primary route. Credential checks and the ward roster are one action away. The diagram moves into a disclosure, giving daily tasks priority over implementation details.

The dashboard uses shared page titles, statistics and cards backed by a read model. Native links and a disclosure preserve keyboard behavior. Two-column mobile statistics keep related totals together.
Changed files: src/features/dashboard/DashboardPage.tsx, src/design-system.css, src/app/router.tsx.

## Reproduce the browser checks

Use the setup instructions below and run the development server at the repository root. Install Chromium with `npx playwright install chromium`. Run `node portfolio-check.cjs http://localhost:5173` with your development origin. The hosted build uses a separate Vite base path. The keyboard checks cover 390, 820 and 1360 px in Chromium. They do not certify screen reader support. Portfolio changes were developed with AI assistance.

---

<p align="center">
  <img src="docs/media/project-banner.svg" alt="CareRoster — Hospital staffing and ward operations" width="100%">
</p>

<p align="center"><strong>Hospital staffing and ward operations</strong></p>

<p align="center"><a href="#overview">Overview</a> · <a href="#explore">Explore</a> · <a href="#getting-started">Getting started</a></p>

<p align="center"><code>React</code> · <code>TypeScript</code> · <code>Vite</code></p>

## Overview

**CareRoster** is a React and TypeScript application for hospital staffing and ward operations. Explore its records, workflows, and operational views from the local workspace.

This project belongs to a related operations-application portfolio and shares foundation code and conventions with sibling repositories.

![CareRoster: actual local application overview with fixture data](docs/media/overview.png)

*Actual application capture using local fixture data.*

## Explore

- Ward roster coverage
- Patient acuity balance
- Clinical credential validity
- Clinical shift handoff
- Agency staff booking
- Isolation-room coverage
- Bed-state synchronization
- Escalation policy version

## AI code evaluation and regression engineering

I use CareRoster to evaluate and correct AI-generated JavaScript and TypeScript code through concrete bugs and executable tests. My work includes implementing staffing rules, tracing dependencies between coverage and transfer approval, reviewing proposed fixes, and designing regression cases for benchmark-style debugging tasks.

The evaluation focus is whether a patch handles boundary conditions and changing credentials while preserving valid assignments, review authority, and saved work.

| Engineering focus | Published test evidence |
| --- | --- |
| Resource-specific shift conflicts, touching intervals, and invalid intervals | [Shift-overlap tests](src/staffing/coverage-matrix/shift-overlap.test.ts) |
| Persisted qualified coverage, protected approved rosters, and stale approval after credential expiry | [Shift-ledger regression tests](src/staffing/coverage-matrix/shiftLedger.test.ts) |
| Non-destructive recovery, keyboard focus, scoped recovery downloads, and separation of storage corruption from missing records | [Workflow recovery tests](src/workspace/WorkflowRecovery.test.tsx) |

### Reproduce and review a change

After the setup below, run focused tests and the broader checks defined in [package.json](package.json):

```bash
npm test -- src/staffing/coverage-matrix/shift-overlap.test.ts src/staffing/coverage-matrix/shiftLedger.test.ts src/workspace/WorkflowRecovery.test.tsx
npm run check
npm run test:e2e
```

`npm run check` includes the architecture tests and architecture check, linting, unit/component tests, type checking, and the application build. In code review, I check that fixes preserve valid workflows, reject stale or invalid operations, and retain users' saved data when recovery is needed.

## Getting started

Node.js requirement: `>=20.19 <21`. Use the package manager specified in [package.json](package.json).

```bash
git clone https://github.com/Akrambadr99/CareRoster.git
cd CareRoster
npm ci
npm run dev
```

Open the URL printed by the development server.

### Development commands

| Command | Script defined by this project |
| --- | --- |
| `npm run dev` | `vite` |
| `npm run typecheck` | `tsc -b` |
| `npm run lint` | `eslint . --max-warnings 0` |
| `npm run test` | `vitest run` |
| `npm run test:e2e` | `playwright test` |
| `npm run build` | `npm run typecheck && vite build && node scripts/check-entry-budget.mjs` |

See the project guide below for browser installation and any service-specific setup.

## Project notes

The preview uses local fixture data. Workflow and role controls demonstrate application behavior; this page does not imply a certified, hosted, or production-integrated service.

<details>
<summary><strong>Project guide, technical details, and existing documentation</strong></summary>

# CareRoster

Hospital staffing and ward operations. A local-first React 19 operations platform with typed records, versioned commands, role-separated workflow transitions, cross-record validation, retry-safe receipts, immutable audit evidence, analytics, and direct Chromium journeys.

## Runtime

- Node 20.19.x
- npm 10.8.2
- npm ci
- npm run check
- npm run test:e2e

No external service is required. All deterministic fixtures and persistence adapters are local.

</details>

---

<p align="center"><a href="https://github.com/Akrambadr99?tab=repositories">Explore the portfolio</a></p>
