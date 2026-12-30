# BEJ310-Auto-Workshop

**T02 · Auto Workshop Service & Job Card System** · Individual coursework

A service advisor assigns a car to a bay and a mechanic, records parts and labour, then closes the job. Car owners can follow their own repairs and view itemised invoices.

**Stage: planning.** This repository contains project management documents only. There is no runnable application yet. Target stack: JDK 25, Maven, Spring Boot 4, Thymeleaf, Spring Security and Spring Data JPA.

## Delivery workflow

1. Pick one Planner card. Use its ID in the branch, commit and PR title. Example: `[JOB-01] Open a job card` → `feature/job-01-open-job` → `feat(JOB-01): open a job card`.
2. Branch from the latest `develop` when starting work. Use `feature/` for one feature and `bugfix/` for one defect. Never mix unrelated fixes. Design, documentation and tests have their own branches.
3. Open one PR to `develop`. Record acceptance evidence and the PR URL on the card. For UI changes include the Stitch screen and revision. Use IDs instead of publishing private school links.
4. Move the card through **Backlog → Ready → In Progress → Review → Done**. Only close it after checking the merged result. Release via PR from `develop` to `main`; tag the accepted submission `v1.0`.

Planner and GitHub are reconciled manually. The requirement register tracks scope, not completion. Only active work gets a branch.

## AI assistance log

| ID | Tool | Request |
|---|---|---|
| PM-01 | Hermes (Axel) | Organise the individual project, split the requirements and set up the branch and review workflow. |
| UI-01 | Claude, Google Stitch | Outline the admin and owner screens, including allocation failures, warranty and completed states. |
| UI-01 | Hermes (Axel) | Build and exercise the [APEX V1 design prototype](docs/ui/Apex-v1.html) before implementation. Open the downloaded HTML locally. Demo roles and data are simulated; refresh resets changes. This is not the Spring Boot application. |
| DB-01 | Codex | Plan entity relationships, access boundaries, transactions and test cases against the brief. |

Update this log per requirement as work proceeds. Use fictional data only. Add verified setup instructions, database configuration and demo logins before release.
