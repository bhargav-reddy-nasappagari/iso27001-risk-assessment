# Decision and Experiment Log
## ISO/IEC 27001:2022 Information Security Risk Assessment — NEXORA Technologies

**Project type:** Academic / Self-directed GRC project  
**Organisation:** NEXORA Technologies (Hypothetical)  
**Reference framework:** ISO/IEC 27001:2022  
**Repository:** https://github.com/bhargav-reddy-nasappagari/iso27001-risk-assessment  
**Log status:** Initial version  
**Last updated:** 11 December 2026

---

## 1. Purpose

This log records significant project decisions, organisational assumptions, methodological choices, and experiments or validation activities.

It is intended to:

- Preserve the reasoning behind important project decisions.
- Maintain consistency across assessment documents.
- Track assumptions requiring further validation.
- Record changes to methodology and assessment design.
- Distinguish planned activities from completed work.

All organisational details and evidence created for this project must remain explicitly identified as hypothetical or simulated.

---

## 2. Decision Log

### DL-001 — Selection of the hypothetical organisation

| Field | Details |
|---|---|
| Date | Initial project planning |
| Decision | Use NEXORA Technologies as the hypothetical organisation. |
| Rationale | A small software development and IT services company provides a realistic environment for exploring information security risks involving customer information, source code, databases, cloud infrastructure and employee systems. |
| Outcome | Accepted |
| Impact | Establishes the organisational context for the entire assessment. |

**Established organisational baseline:**
- Location: India (hypothetical).
- Organisation size: 35 employees.
- Business activities: Custom web application development, application maintenance, database management and support, and IT services.
- Departments: Software Development (12), IT and Operations (8), Management, HR, Sales and Support (15).

### DL-002 — Definition of assessment scope

| Field | Details |
|---|---|
| Date | Milestone 01 |
| Decision | Include employee endpoints, identity management, development and internal servers, cloud-hosted applications, customer databases, GitHub repositories, Microsoft 365, backups, security monitoring and incident response. |
| Rationale | These areas represent the principal information-processing environment and supporting services of the hypothetical organisation. |
| Outcome | Accepted |
| Impact | Establishes the boundaries for asset identification and subsequent risk assessment. |

**Explicit exclusions:**
- Physical security operations of third-party cloud data centres.
- Internal security operations of external service providers.
- Client-owned infrastructure outside NEXORA's administrative control.
- Detailed source-code security reviews of individual client applications.

Third-party dependencies remain relevant wherever they influence NEXORA's information security risks.

### DL-003 — Evidence and simulation integrity

| Field | Details |
|---|---|
| Date | Initial project planning |
| Decision | Organisational information and assessment evidence will be explicitly labelled as hypothetical, simulated or reference-derived. |
| Rationale | Prevents constructed information from being misrepresented as actual organisational observations or audit evidence. |
| Outcome | Accepted |
| Impact | Applies to questionnaires, observations, evidence records, control assessments and final conclusions. |

**Constraints:**
- No claims of actual stakeholder interviews, site visits, configuration reviews or penetration tests.
- No claims of verified control effectiveness.
- No actual ISO 27001 certification or compliance determination.
- Simulated evidence must document its construction method and limitations.

### DL-004 — Employee working arrangement

| Field | Details |
|---|---|
| Date | 11 December 2026 |
| Decision | Assume a hybrid working arrangement with approved remote work. |
| Rationale | Reflects a plausible working model for a modern software development and IT services organisation, providing employee flexibility while retaining office-based operations. |
| Outcome | Agreed scenario assumption |
| Impact | Employee endpoints, remote access, identity management and endpoint security must be considered during asset identification and risk assessment. |

### DL-005 — Cloud ownership and responsibility

| Field | Details |
|---|---|
| Date | 11 December 2026 |
| Decision | NEXORA administers its cloud tenant and application workloads. The cloud provider manages the underlying infrastructure. |
| Rationale | Establishes a practical shared-responsibility boundary between the organisation and its cloud service provider. |
| Outcome | Agreed scenario assumption |
| Impact | Cloud configurations, administrative access, workload security and provider dependencies remain relevant to the assessment. |

The provider's underlying infrastructure and physical data-centre operations remain outside the direct assessment scope.

### DL-006 — Customer database responsibility

| Field | Details |
|---|---|
| Date | 11 December 2026 |
| Decision | Assume PostgreSQL databases are hosted in the cloud and administered by NEXORA's IT and Operations team. |
| Rationale | Provides a consistent responsibility model for customer information storage and database administration. |
| Outcome | Agreed scenario assumption |
| Impact | Database access, privileged accounts, backups, monitoring and data protection become relevant assessment areas. |

### DL-007 — Separation of security responsibilities

| Field | Details |
|---|---|
| Date | 11 December 2026 |
| Decision | Separate operational security responsibilities, management governance responsibilities and individual risk ownership. |
| Rationale | Avoids assigning all security accountability to IT administrators or treating management as responsible for routine technical operations. |
| Outcome | Agreed scenario assumption |
| Impact | Provides a basis for assigning asset owners, custodians and risk owners. |

**Responsibility allocation:**

**IT and Operations**
- Identity and access administration.
- Endpoint and server security maintenance.
- Cloud security configuration within NEXORA's responsibility.
- Security monitoring and incident investigation.
- Vulnerability management.
- Backup and recovery operations.
- Incident response and escalation.

**Management**
- Approval of information security policies and objectives.
- Allocation of security resources.
- Assignment of responsibilities and accountability.
- Oversight of significant information security risks.
- Review of security performance and improvement activities.

**Risk owners**
- Evaluation of risks within their areas of accountability.
- Approval of risk treatment plans.
- Acceptance of residual risks in accordance with defined acceptance criteria and delegated authority.
- Escalation of risks exceeding their authority or acceptance criteria.

### DL-008 — Information asset locations

| Field | Details |
|---|---|
| Date | 11 December 2026 |
| Decision | Establish logical information storage locations for the hypothetical organisation. |
| Rationale | Provides an initial basis for identifying information assets, supporting technology and dependencies. |
| Outcome | Agreed scenario assumption |
| Impact | Guides asset identification and classification. |

**Assumed locations:**

| Information | Assumed location |
|---|---|
| Customer information | Cloud-hosted PostgreSQL databases |
| Source code and development artefacts | GitHub repositories |
| Corporate and employee information | Microsoft 365 |
| Backups | Designated backup storage |

**Qualification:** Actual storage regions, data residency, contractual requirements and applicable legal obligations have not been verified. No assumption of India-only data storage or regulatory compliance is made.

### DL-009 — Distinction between asset ownership and custody

| Field | Details |
|---|---|
| Date | Milestone 02 planning |
| Decision | Distinguish asset owners, custodians and external service providers in asset records. |
| Rationale | Ownership represents accountability, custody represents operational responsibility, and service provision represents an external dependency. These roles are not interchangeable. |
| Outcome | Accepted design principle |
| Impact | Asset inventory and ownership records must use separate responsibility fields. |

### DL-010 — Risk assessment and control traceability

| Field | Details |
|---|---|
| Date | Initial project planning |
| Decision | Maintain traceability between assets, risk scenarios, risk ratings, applicable controls, findings, treatment recommendations and evidence requirements. |
| Rationale | Ensures assessment conclusions can be followed back to their supporting records. |
| Outcome | Established project requirement |
| Impact | All subsequent assessment registers must support consistent references and identifiers. |

---

## 3. Methodological Design Decisions

The following choices are established in the project blueprint but still require detailed implementation and validation.

| ID | Design choice | Current status |
|---|---|---|
| MD-001 | Use a qualitative or semi-quantitative risk assessment approach. | Planned |
| MD-002 | Use likelihood and impact scales from 1 to 5. | Planned |
| MD-003 | Calculate initial risk scores using Likelihood × Impact. | Planned |
| MD-004 | Define risk categories and acceptance thresholds before scoring. | Pending detailed definition |
| MD-005 | Consider risk modification, avoidance, sharing/transfer and retention as treatment options. | Planned |
| MD-006 | Assess control applicability, assumed implementation, simulated evidence, deficiencies and improvements. | Planned |
| MD-007 | Do not treat the existence of a control as proof of its effectiveness. | Established design principle |
| MD-008 | Maintain evidence identifiers, sources, simulation methods, observations and limitations. | Established design principle |

**Important:** The 1–5 scoring model is a project-selected assessment method. It is not a numerical formula prescribed by ISO/IEC 27001:2022.

---

## 4. Experiment and Validation Log

No technical experiments, actual organisational interviews, configuration reviews or vulnerability assessments have been conducted as of this log's creation.

The following table records the validation activities that have been completed or remain to be performed.

| ID | Activity | Status | Result / limitation |
|---|---|---|---|
| EV-001 | Review of Milestone 01 repository deliverables | Completed | Organisation profile, assessment scope, interested-party register and infrastructure diagram were reviewed for consistency. |
| EV-002 | Review of organisational assumptions | Completed | Five assumptions were discussed and agreed as hypothetical scenario decisions. |
| EV-003 | Review of security responsibility allocation | Completed | Operational security, governance and risk ownership were separated conceptually. |
| EV-004 | Validation of actual organisational practices | Not performed | NEXORA is hypothetical; no actual organisation exists to validate. |
| EV-005 | Asset inventory and classification | Pending | To be developed during Milestone 02. |
| EV-006 | Information-gathering questionnaire | Pending | To be designed and populated only with clearly labelled simulated information. |
| EV-007 | Risk scoring methodology validation | Pending | To be reviewed before assigning risk ratings. |
| EV-008 | Technical vulnerability testing | Not performed | Any future lab-based testing must be explicitly scoped and authorised; it cannot be represented as testing of a real NEXORA environment. |

### Experiment recording requirements

For future technical or analytical experiments, record:

1. Experiment ID and date.
2. Objective and question being investigated.
3. Environment, tools and inputs.
4. Procedure or methodology.
5. Observed results.
6. Interpretation and limitations.
7. Decision or change resulting from the experiment.
8. Supporting evidence or repository reference.

An experiment must record what actually happened. A planned activity must never be recorded as a completed experiment.

---

## 5. Open Actions and Follow-up Items

| ID | Action | Priority | Status |
|---|---|---|---|
| ACT-001 | Create a formal organisational assumptions and decision record in the repository. | High | Pending |
| ACT-002 | Clarify the organisation profile's use of the term "operating model" so it does not imply that the employee working arrangement is already established independently. | Medium | Pending |
| ACT-003 | Identify information and supporting technology assets. | High | Pending |
| ACT-004 | Define classification levels and handling requirements. | High | Pending |
| ACT-005 | Establish asset owner and custodian roles. | High | Pending |
| ACT-006 | Define the simulated information-gathering approach. | Medium | Pending |
| ACT-007 | Define risk acceptance criteria and scoring thresholds before risk evaluation. | High | Pending |
| ACT-008 | Clarify cloud, contractual and data residency assumptions if relevant evidence becomes available. | Medium | Pending |
| ACT-009 | Populate the repository README before project finalisation. | Medium | Pending |

---

## 6. Current Project Position

**Milestone 01 — Organisation Profiling and Scope Definition**

Status: Completed and reviewed, with minor documentation clarification identified.

Deliverables reviewed:
- Organisation profile.
- Assessment scope.
- Interested-party register.
- Initial infrastructure diagram.

**Milestone 02 — Asset Identification and Information Gathering**

Status: Next milestone.

Planned deliverables:
- Asset inventory.
- Asset classification register.
- Asset ownership records.
- Information-gathering questionnaire.
- Simulated observation and evidence records.
- Updated infrastructure diagram.

### Working principles going forward

1. Record significant decisions when they are made, not retrospectively from memory.
2. Give each decision a stable identifier.
3. Record the rationale and consequences, not merely the selected option.
4. Separate assumptions from verified information.
5. Record methodological changes and their impact on existing assessment records.
6. Never fabricate experiments, observations or evidence.
7. Revisit earlier decisions when later findings invalidate their assumptions.

**End of initial log.**