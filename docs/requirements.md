# BEJ310-Auto-Workshop · Requirement register

Branch names are reserved, not evidence of implementation. Keep the ID when moving cards. UI work includes a dated Stitch reference on its card. JOB-01 depends on JOB-03 and JOB-04; implement capacity checks before exposing the form.

| ID | Planner card | Branch | Acceptance check |
|---|---|---|---|
| PM-02 | Publish the requirement register | `docs/pm-02-requirement-register` | Every card maps to one unique branch and acceptance check. |
| UI-01 | Map the workshop flows in Stitch | `design/ui-01-stitch-outline` | Record the revision, login, advisor and owner flows, including allocation failures and read-only states. |
| DB-01 | Draw the workshop ERD | `docs/db-01-workshop-erd` | Show six domain entities, separate login, keys and cardinalities for Session 4. |
| APP-01 | Bootstrap the Maven application | `feature/app-01-boot-setup` | Run Spring Boot 4 on JDK 25 with mvn spring-boot:run. |
| DB-02 | Map workshop data with JPA | `feature/db-02-jpa-mapping` | Persist the ERD with repositories and parameterised queries. |
| DB-03 | Seed fictional workshop data | `feature/db-03-demo-seed` | Start from an empty database with four bays, six mechanics and a login per role. |
| AUTH-01 | Implement form login | `feature/auth-01-form-login` | Authenticate with Spring Security and BCrypt and reject invalid credentials. |
| AUTH-02 | Enforce role permissions | `feature/auth-02-role-access` | Refuse cross-role page access with 403 even via direct URLs. |
| ADM-01 | Manage vehicle records | `feature/adm-01-vehicle-records` | Validate vehicle details and associate each car with its owner. |
| JOB-01 | Open a job card | `feature/job-01-open-job` | Capture vehicle, bay and mechanic together in a transactional service. |
| JOB-03 | Prevent double allocation of a bay | `feature/job-03-bay-capacity` | Reject a second open job without partial writes. |
| JOB-04 | Enforce mechanic capacity | `feature/job-04-mechanic-capacity` | Allow two open jobs and reject a third with an explanation. |
| JOB-05 | Record replacement parts | `feature/job-05-parts` | Itemise part identity, quantity and price on an active job. |
| JOB-06 | Calculate labour charges | `feature/job-06-labour` | Use configurable Junior RM40 and Senior RM70 hourly rates with BigDecimal. |
| JOB-07 | Apply the 90-day parts warranty | `feature/job-07-warranty` | Match a completed job for the same vehicle and part; show Warranty and RM0 when eligible. |
| JOB-02 | Calculate invoice totals | `feature/job-02-invoice` | Add parts and labour without billing covered parts. |
| JOB-08 | Complete and lock a job | `feature/job-08-complete-job` | Release capacity and reject further edits at service level. |
| CUST-01 | Return the owner job list as JSON | `feature/cust-01-my-repairs-api` | DTOs include repair status only for the authenticated owner's vehicles. |
| CUST-02 | Display My Repairs with fetch | `feature/cust-02-repair-status` | Send CSRF token, check res.ok and handle empty and error states. |
| CUST-03 | Display the owner invoice | `feature/cust-03-owner-invoice` | Render itemised charges in Thymeleaf and deny access to another owner's invoice. |
| QA-01 | Demonstrate transaction rollback | `test/qa-01-rollback` | Force a failure after the first write and verify no partial changes remain. |
| QA-02 | Show inline form errors | `feature/qa-02-validation` | Show @Valid messages beside fields without stack traces. |
| QA-03 | Render friendly error pages | `feature/qa-03-error-pages` | Unknown paths return 404 and forbidden pages return 403. |
| EXT-01 | Extension: approve additional repairs | `feature/ext-01-extra-work-approval` | Only add extra work after owner approval; reject leaves the bill unchanged. Required above 79%. |
| DOC-01 | Document setup and AI use | `docs/doc-01-setup-guide` | Verify database settings, login examples and per-requirement AI disclosures. |
| REL-01 | Prepare v1.0 submission | `docs/rel-01-submission` | Check lecturer access, four commit days, peer PR review with three comments and three-minute role, CRUD, fetch and rollback recording. Tag after release merge. |
