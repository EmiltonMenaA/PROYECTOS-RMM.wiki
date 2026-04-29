

## Important Notes

**For each sprint** it is necessary to maintain a repository of the ceremonies held within the team, with their respective evidence (recordings, photos, meeting minutes). This evidence will have weight in the evaluation rubric.

---

## Sprint 2

**OBJECTIVE**: In this Sprint we focus on iterating and improving the implementation of the product. **SUBSTANTIAL PROGRESS IS EXPECTED AT THE DEVELOPMENT LEVEL.**

### Deliverables

## 1. Second Version of the Business Case

For the Business Case work, you must update the document in the Wiki with the structure detailed in the "Business Case Scheme". For the Sprint 2 delivery you should only develop the following sections:

# 1.1 Finances

ObraTrack is an internal tool for PROYECTOS-RMM, a civil and industrial engineering company. It is not a commercial product. The budget reflects the real cost of building the platform to digitize the company's construction site management.

---

### Pre-Operation Budget

| ITEMS | UNIT | UNIT COST | QUANTITY | SUBTOTAL |
|-------|------|-----------|----------|----------|
| **PERSONNEL** | | | | |
| Full Stack Developer – tech lead | Hour | $20,000 | 320 h | $6,400,000 |
| Frontend Developer / QA | Hour | $16,000 | 200 h | $3,200,000 |
| PM / Scrum Master (shared role) | Hour | $16,000 | 80 h | $1,280,000 |
| **LICENSES & TOOLS** | | | | |
| Cloudinary Plus – photo evidence storage (~50 GB, 225 credits/month) | Subscription | $426,000/month | 4 months | $1,704,000 |
| **DIGITAL ASSETS** | | | | |
| Web domain .com or .co (1 year) | Year | $55,000 | 1 | $55,000 |
| **TRANSPORT** | | | | |
| Travel to PROYECTOS-RMM offices in Medellín | Trip | $10,000 | 12 | $120,000 |
| **CONTINGENCY (5% of personnel cost)** | | | | |
| Reserve for requirement adjustments and additional meetings | Global | $543,000 | 1 | $543,000 |
| | | | **TOTAL** | **$13,302,000** |

---

### Operation Budget

Once ObraTrack is in production and being used by the PROYECTOS-RMM team, the company will take on the following costs. As an internal tool, there are no distribution costs or commissions.

#### Fixed Costs

| Item | Monthly cost (COP) |
|------|--------------------|
| VPS Hosting – 2 vCPU, 2 GB RAM (HostDime Colombia) | $160,000 |
| Cloudinary Plus – storage and delivery of construction photo evidence (~50 GB / 225 credits) | $426,000 |
| Monthly PostgreSQL backup on AWS S3 (~10 GB) | $43,000 |
| Web domain (monthly from annual cost) | $4,600 |
| Technical maintenance and support – minimum hours from development team | $150,000 |
| **TOTAL MONTHLY FIXED COSTS** | **$783,600** |

#### Variable Costs

Costs that grow based on actual usage. For PROYECTOS-RMM the most critical factor is the volume of photo evidence: the more active projects and field supervisors, the more storage consumed.

| Item | Cost per unit |
|------|--------------|
| Additional storage on AWS S3 if Cloudinary quota is exceeded (at $0.023 USD/GB/month) | ~$100/GB additional |

### 1.2. Risks

# Risk Inventory and Management — RMM Project

Construction management web system: React/Vite, Node/Express, PostgreSQL, JWT, photographic evidence (local storage / Cloudinary / AWS S3).

---

## Risk Inventory

| Code | Risk | Description |
|------|------|-------------|
| R1 | Server failure (power) | Power outage or instability that leaves the host without service for a few minutes due to UPS failure or another electrical component. |
| R2 | Database unavailability or failure | PostgreSQL stopped, connection error, full disk or corruption, or failed restoration: the API stops serving and affects the integrity/continuity of projects, reports, and evidence metadata. |
| R3 | Security compromise or asset loss | Leakage of `JWT_SECRET` or other credentials (e.g. poorly managed `.env`), attack on authentication or file uploads; or loss of photo backups (S3, Cloudinary or local storage) due to deletion, quota, or backup copy errors. |

*Adjust probability/impact descriptors according to the team’s criteria or the course requirements.*

---

## Probability and Impact Matrix (suggested placement)

Cross the **row (probability)** with the **column (impact)** and place the code in the corresponding cell.

|  | Negligible | Marginal | Moderate | Critical | Catastrophic |
|--|:----------:|:--------:|:--------:|:--------:|:------------:|
| **Certain** | — | — | — | — | — |
| **Very likely** | — | — | — | — | — |
| **Possible** | — | — | *(optional)* | **R2** | — |
| **Unlikely** | — | — | **R1** | **R3** | — |
| **Rare** | — | — | — | — | *(R3 if legal/reputational impact is considered catastrophic)* |

- **R1** — Typically: **Unlikely** × **Moderate** (brief power outage, service inaccessible for a few minutes).  
- **R2** — Typically: **Possible** × **Critical** (prolonged outage or loss of business data).  
- **R3** — Typically: **Unlikely / Rare** × **Critical or Catastrophic** (depending on regulation or organizational policy).  

*If the “Certain” row in the template is a naming error, align the criterion with the course base document.*

---

## RACI Matrix (Risk Management)

Codes: **R** = Responsible, **A** = Accountable, **C** = Consulted, **I** = Informed.

| Risk management activity | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Stakeholder |
|--------------------------|:------------------:|:-----------------:|:--------------:|:-----------:|
| 1. Identify risks | A | R | C | I |
| 2. Analyze and prioritize risks (probability and impact) | A | C | R | I |
| 3. Define and approve mitigation plans | A | C | R | C |
| 4. Monitor risks and deviations | I | A | R | I |

*Adapt according to the “Stakeholder” role in your context (client, construction management, etc.).*

---

## Mitigation Strategies

Strategies must be consistent with responsibilities, relevant to the probability, and effective against the impact.

| Code | Mitigation strategy | Responsible (suggested) |
|------|---------------------|-------------------------|
| R1 | Properly sized UPS, periodic battery maintenance and testing; orderly shutdown if alarms persist; evaluate redundancy (second node, cloud, generator set) and document RTO. | Operations / deployment + Tech Lead (availability requirements) |
| R2 | Automated PostgreSQL backups, restoration testing, monitoring of database space and health, and a documented action plan (runbook) for incidents. | Tech Lead (+ DBA or operations if available) |
| R3 | Secrets outside the repository, credential rotation, HTTPS, least-privilege permissions in storage, limits and validation on file uploads, and evidence backup; access review and, if applicable, additional controls (e.g. rate limiting, allowlist of file types). | Tech Lead (implementation) + PO / Stakeholder (policy acceptance) |

---


## 2. Usability Testing Protocol

The project has a planned usability testing strategy to validate the user experience of end users (administrator and supervisor) in critical MVP flows.

### Planned Tasks

| # | Task | Target User |
|---|---|---|
| T1 | Review panel and handle notifications | Administrator |
| T2 | Create and organize a project | Administrator |
| T3 | Manage supervisors by project | Administrator |
| T4 | Register and consult report | Supervisor / Administrator |

### Hypotheses and Evaluation Criteria

| Hypothesis | Metric |
|---|---|
| Administrators can complete key dashboard tasks without external support | Success rate ≥ 85%; Time < 2.5 min |
| Project creation and city classification is clear and consistent | Error rate < 15%; First-attempt success ≥ 80% |
| Supervisor assignment/unassignment is intuitive | Time < 3 min; Critical errors = 0 |
| The reports flow allows users to find statuses quickly | Accuracy ≥ 90%; Satisfaction ≥ 4/5 |

### Execution Parameters

- **Participants**: 6-8 end users (4 administrators, 2-4 supervisors)
- **Format**: Moderated sessions of 30-40 minutes
- **Evidence**: Screen recording, times, errors, comments, post-test survey
- **Execution**: Sprint 3
- **Expected Result**: UX improvements backlog prioritized by severity

**Status**: **PLANNED PROTOCOL - READY FOR SPRINT 3**

---

## 3. Automatic Software Testing

The project must have an automatic testing strategy that guarantees the quality and proper functioning of the application.

The proposed strategy combines **unit, integration and E2E tests** to cover business logic, API contracts, and critical user flows in the MVP.

---

### Testing Strategy

| Functionality | Test Type | Justification |
|---|---|---|
| Calculation of project progress (`progress_percent`) in backend | Unit | Validates pure business rules (ranges, rounding, cases without reports) quickly and in isolation. Reduces regressions in dashboard metrics and project cards. |
| Normalization of report statuses (pending/review/completed) | Unit | Deterministic transformations; unit tests easily detect label inconsistencies and mappings used by frontend filters and badges. |
| Authentication and authorization routes (`/auth`, roles, permissions) | Integration (API + test DB) | Requires verifying real interaction between JWT middleware, roles in database and HTTP responses (401/403/200). Unit tests don't capture the complete contract well. |
| Project CRUD (create/edit/list with city and location) | Integration | Confirms that routes persist and return correct data (including migrations and new fields like `city`) and avoids contract errors between backend and frontend. |
| Real-time notifications via SSE (`/dashboard/stream`) | Integration + Scenarios | Requires validating connection, `summary/notification/unchanged` events, reconnection and payloads. It's a temporal/event-driven behavior, ideal for controlled scenarios. |
| Administrative panel (summary + notification counter) | Component Integration (frontend) | Verifies that `AdminSummaryPanel` and `Dashboard` synchronize state (read/unread) without render warnings or badge misalignment. |
| Project filters by status and city | Scenarios (frontend testing) | Evaluates functional user behavior (filter combination, expected results, empty messages) beyond an isolated function. |
| "Create project and see it classified by city" flow | E2E | Covers the complete journey UI → API → DB → UI, where real integration failures appear (empty fields, incorrect classification, view refresh). |
| "Create report and view notification" flow | E2E | Validates the main business objective under near-production conditions: report creation, SSE emission, panel visualization and read/unread status change. |
| Dashboard initial load (metrics and cards) | Basic Performance (smoke) | Allows early detection of degradation in response times and panel render, prioritizing user experience on the most critical screen. |

---

### User Stories Coverage Matrix

| User Story | Test Type | Happy Path | Alternative Flow |
|---|---|---|---|
| US-09: View administrative dashboard | Integration + Performance | Dashboard loads with data | Dashboard without notifications |
| US-10: Receive notifications | Integration + Scenarios | SSE emits notification | Automatic reconnection |
| US-12: Edit construction project | Integration | Successful project edit | Validate required field |
| US-14: Classify projects by city | Integration | Correct classification | No city assigned |
| US-15: View project progress percentage | Unit | Correct calculation 0-100% | No reports registered |

---

### Suggested Tools and Framework

| Test Type | Suggested Tool | Framework |
|---|---|---|
| **Unit** | Jest / Vitest | Testing Library (for components) |
| **Integration** | Supertest / Postman | Jest + DB fixtures |
| **E2E** | Cypress / Playwright | Selenium (alternative) |
| **Performance** | Lighthouse / WebPageTest | Integrated smoke tests |

---

### Conclusion

The proposed automatic testing strategy guarantees:

- **Coverage of critical logic** through unit tests
- **Validation of API contracts** through integration tests
- **Validation of real flows** through E2E tests
- **Detection of regressions** through CI/CD execution

**Status**: **DOCUMENTED AND APPROVED STRATEGY**

---

## 4. Code Development - MVP V2

### Deliverable

![MVP V2 Architecture](https://github.com/user-attachments/assets/ff97937c-8244-4706-923d-0e32535ca7de)

### Evaluation Criteria

#### Functional Compliance

### Functional Compliance

#### Are the user stories planned for Sprint 2 correctly implemented in the MVP?

**ANSWER: YES, ALL WERE IMPLEMENTED CORRECTLY**

---

### Compliance Evidence

**Total User Stories Completed in Sprint 2: 5**

#### Implemented Stories in the MVP:

| ID | User Story | Status | Description |
|---|---|---|---|
| US-09 | View administrative dashboard |  Completed | Administrative dashboard implemented and functional |
| US-10 | Receive notifications |  Completed | Real-time notification system implemented |
| US-12 | Edit construction project |  Completed | Construction project editing functional |
| US-14 | Classify projects by city |  Completed | Project classification by city implemented |
| US-15 | View project progress percentage |  Completed | Progress percentage visualization implemented |

---

### Core Functionalities Delivered

- **Administrative Dashboard**: Comprehensive system visualization implemented
- **Notification System**: Real-time notifications implemented
- **Project Management**: Construction project editing functional
- **Project Classification**: City-based filtering implemented
- **Progress Tracking**: Project progress percentage visualization

---

### Completion Metrics

- **Stories Completed in Sprint 2**: 5
- **Status**: All implemented correctly
- **Planned Completion Rate**: 100%
- **Substantial Progress**: Yes

---

### Conclusion

The team has successfully completed the implementation of all user stories planned for Sprint 2. The 5 developed functionalities (administrative dashboard, notifications, project editing, classification and progress tracking) were correctly implemented in MVP V2 and demonstrate substantial progress at the development level.

**Status**: **APPROVED**

#### Technical Management of Development

### Technical Management of Development

#### Were development tools such as Git used appropriately?

**YES, ALL DEVELOPMENT TOOLS WERE USED APPROPRIATELY**

---

### Git and Version Control Usage

#### Implemented Practices:

| Practice | Status | Description |
|---|---|---|
| **Working in Branches** |  Implemented | Feature-specific branches created, keeping main stable |
| **Semantic Commits** |  Implemented | Clear and descriptive commit messages documenting changes |
| **Push to Remote** |  Implemented | Constant synchronization of local code with remote repository |
| **Pull Requests (PR)**|  Implemented | PRs created for all functionalities with code review |
| **Merge to Main** | Implemented | Integration of validated code to main branch |
| **Integrated CI/CD** | Implemented | Automatic corrections guided by CI pipeline (format and dependencies) |

---

### Git Workflow

```
Feature Branch (US-XX)
    ↓
Semantic commits with clear messages
    ↓
Push to remote
    ↓
Pull Request created
    ↓
CI validation (static analysis, dependencies)
    ↓
Merge to main (once approved)
```

### Technical Management Conclusion

The team has demonstrated **excellent mastery of development tools** with an organized Git flow, clear commits, structured PRs and automatic validation through CI/CD. The repository contains the complete MVP codebase properly documented.

---

### Repository Completeness

**Does the repository contain all the code corresponding to the MVP?**

Yes, the repository contains the MVP code (frontend, backend, routes, migrations, utilities and operational documentation).

---

**Last Update**: 20/04/2025  
**Responsible**: [PROYECTOS RMM / Emilton Mena Acevedo]
