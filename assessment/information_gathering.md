# Information Gathering and Assessment Observation Register

**Organisation:** NEXORA Technologies (hypothetical, India)  
**Project:** Information Security Risk Assessment and ISO/IEC 27001:2022 Control Mapping  
**Document status:** Milestone 02 consolidated assessment documentation  
**Assessment basis:** Academic/self-directed simulation; no real organisational audit or verification has occurred.

## 1. Purpose

This document records the information-gathering approach, questionnaire structure and approved assessment observations used to establish the asset and security-practice baseline for later risk identification. It is not an audit report and does not claim actual control implementation or non-implementation.

## 2. Organisation and scope baseline

NEXORA is modelled as a 35-person software development and IT services company. Activities include custom web application development, client application maintenance, database management/support, technical support and IT services.

| Department | Headcount |
|---|---:|
| Software Development | 12 |
| IT & Operations | 8 |
| Management, HR, Sales and Support | 15 |
| **Total** | **35** |

Technology baseline: Windows employee endpoints; Ubuntu development/internal servers; cloud-hosted application infrastructure; PostgreSQL databases; GitHub repositories; Microsoft 365 collaboration.

Scope includes endpoints and IAM, servers, cloud workloads, customer information/databases, source code, collaboration, backup/recovery, monitoring and incident response. Exclusions include physical security of third-party cloud data centres, providers' internal security operations, client infrastructure outside NEXORA control, and detailed source-code review of individual client applications. Third-party dependencies remain in scope where they affect NEXORA risk.

## 3. Assumptions and known unknowns

- Hybrid working and approved remote work are assumed.
- NEXORA administers its cloud tenant/workloads; the provider manages underlying infrastructure.
- PostgreSQL is cloud-hosted and administered by IT & Operations.
- IT & Operations is assumed responsible for daily security operations, IAM, endpoint/server/cloud configuration, monitoring, vulnerability management, backup/recovery and incident response.
- Management is assumed responsible for governance, policy/objective approval, resourcing, responsibility assignment and oversight of significant risks.
- Risk owners are expected to assess risks, approve treatments and accept residual risks within authority, escalating beyond that authority. Formal appointments and authority limits are unknown.
- Customer information is in cloud PostgreSQL; source code/development artefacts in GitHub; employee/corporate information in Microsoft 365; backups in designated backup storage. Exact providers, regions, residency, and some other information locations are unknown.
- Do not infer a cloud provider, IAM product, monitoring platform, backup technology, retention period, topology, configuration or control implementation where not specified.

## 4. Information-gathering method

The assessment uses a structured questionnaire against the hypothetical baseline. Responses are categorised as:
- **Scenario assumption:** explicitly defined as part of the hypothetical organisation.
- **Simulated observation:** a constructed assessment observation, clearly labelled as simulated.
- **Unknown / not established:** information not provided or not verified.
- **Not applicable:** used only where the question is genuinely outside the defined assessment context.

This classification describes the basis of a response; it does not establish operational truth. No real interviews, site visits, configuration reviews, vulnerability scans, access reviews, backup tests, or control tests have been conducted.

## 5. Questionnaire index

| Section | Questionnaire IDs | Topic |
|---|---|---|
| 3 | IGQ-01–IGQ-06 | Governance, responsibilities and awareness |
| 4 | IGQ-07–IGQ-11 | Asset management, classification and information handling |
| 5 | IGQ-12–IGQ-16 | Identity and access management |
| 6 | IGQ-17–IGQ-21 | Endpoint, server, network and cloud security |
| 7 | IGQ-22–IGQ-26 | Secure development, repositories, databases, configuration and suppliers |
| 8 | IGQ-27–IGQ-31 | Backup, logging, monitoring, incident response and continuity |
| 9 | IGQ-32–IGQ-35 | Legal, contractual, personnel and supplier security |

## 6. Consolidated assessment observations

**Record type:** Assessment observation, not organisational evidence.  
**Assessment period:** Milestone 02 documentation period; exact operational assessment date not applicable to this simulation.  
**Status:** Approved and frozen in seven batches.  
**Limitations:** Findings indicate information not established in the scenario or by project records; they do not prove absence of controls in a real organisation.

| Record ID | Questionnaire | Summary |
|---|---|---|
| OBS-001 | Baseline | Hypothetical 35-person organisation, business activities, technology baseline and scope defined; not independently verified. |
| OBS-002 | Asset identification | 21 candidate assets identified; not verified operational inventory. |
| OBS-003 | Classification | Nine information assets classified using project scheme; not approved organisational policy. |
| OBS-004 | CIA/business criticality | Qualitative project impact and criticality assessments; not measured operational impact. |
| OBS-005 | Ownership | Proposed role-level asset owners and custodians mapped; formal appointments unknown. |
| OBS-006 | IGQ-12–16 | IAM lifecycle, provisioning workflow, privileged access safeguards, authentication and access reviews not established. |
| OBS-007 | IGQ-17–21 | Endpoint/server/network/cloud configurations and safeguards not established; responsibility and cloud boundaries are scenario assumptions. |
| OBS-008 | IGQ-22–26 | Secure development, repository, database, configuration/secrets and supplier oversight practices not established. |
| OBS-009 | IGQ-27–31 | Backup, logging, incident response and continuity arrangements not established; responsibility model is an assumption. |
| OBS-010 | IGQ-01 | Information security policies and formal policy records unknown. |
| OBS-011 | IGQ-02 | Role responsibilities based on OI-04 scenario assumptions; formal records unknown. |
| OBS-012 | IGQ-03 | Risk ownership, authority and escalation principles are assumptions; individual risk owners and authority limits unknown. |
| OBS-013 | IGQ-04 | Role-level asset owner mapping proposed; formal appointments unknown. |
| OBS-014 | IGQ-05 | Operational custodian mapping proposed; individual administrators and procedures unknown. |
| OBS-015 | IGQ-06 | Security awareness and training arrangements unknown. |
| OBS-016 | IGQ-07 | Project inventory exists; operational inventory maintenance and review process unknown. |
| OBS-017 | IGQ-08 | Classification scheme and assignments are project assumptions; formal approval and review unknown. |
| OBS-018 | IGQ-09 | Handling rules defined for assessment purposes; operational enforcement unknown. |
| OBS-019 | IGQ-10 | High-level information locations defined; exact providers, regions and several locations unknown. |
| OBS-020 | IGQ-11 | Retention, archive, return and disposal procedures unknown. |
| OBS-021 | IGQ-12 | IAM operations responsibility assumed; joiner/mover/leaver procedures unknown. |
| OBS-022 | IGQ-13 | Owner approval and IT provisioning proposed; workflow and evidence unknown. |
| OBS-023 | IGQ-14 | INF-09 Restricted and secure handling responsibility assumed; actual privileged access safeguards unknown. |
| OBS-024 | IGQ-15 | Authentication implementation, MFA/SSO/identity provider/password rules unknown. |
| OBS-025 | IGQ-16 | Periodic user and privileged access reviews unknown. |
| OBS-026 | IGQ-17 | Windows endpoints and IT & Operations role defined; endpoint baseline, patching, malware protection, encryption, locking and compliance unknown. |
| OBS-027 | IGQ-18 | Hybrid work assumed; VPN, home-network, device restrictions and remote handling practices unknown. |
| OBS-028 | IGQ-19 | Ubuntu development/internal servers and selected customer software defined; hardening, patching, monitoring and vulnerability practices unknown. |
| OBS-029 | IGQ-20 | Network infrastructure candidate and IT & Operations responsibility within admin boundary; topology, segmentation, remote access and change management unknown. |
| OBS-030 | IGQ-21 | NEXORA cloud tenant/workloads and provider underlying infrastructure assumed; configurations, change review and provider assurance unknown. |
| OBS-031 | IGQ-22 | Secure development requirements, coding standards, review, security tests, remediation and release approvals unknown. |
| OBS-032 | IGQ-23 | GitHub identified; repository permissions, branch protection, contribution approval, secret scanning and admin controls unknown. |
| OBS-033 | IGQ-24 | PostgreSQL cloud-hosted and administered by IT & Operations; database access, privileged accounts, configuration changes, activity monitoring and backup unknown. |
| OBS-034 | IGQ-25 | INF-03 Confidential and INF-09 Restricted; configuration, secrets, certificates and deployment safeguards unknown. |
| OBS-035 | IGQ-26 | GitHub, Microsoft 365, cloud and backup services identified; supplier selection, due diligence, contracts, assurance and reviews unknown. |
| OBS-036 | IGQ-27 | INF-08 and SV-04 identified; exact backup coverage, asset/system scope and scope approval/review unknown. |
| OBS-037 | IGQ-28 | Backup data inherits highest content classification; protection, access, integrity, retention, isolation, restore testing and recovery objectives unknown. |
| OBS-038 | IGQ-29 | INF-07 and SW-04 identified; log sources, collection, protection, retention, review and escalation unknown. |
| OBS-039 | IGQ-30 | IT & Operations incident responsibility and Management oversight assumed; formal reporting, containment, investigation, recovery, notification and post-incident review unknown. |
| OBS-040 | IGQ-31 | Critical assets/services identified; formal business continuity/disaster recovery arrangements, recovery objectives and testing unknown. |
| OBS-041 | IGQ-32 | Customer contractual security, confidentiality, breach notification and availability obligations not established. |
| OBS-042 | IGQ-33 | Applicable legal, regulatory and privacy obligations and review responsibility not established; applicability/compliance undetermined. |
| OBS-043 | IGQ-34 | Screening, confidentiality commitments, onboarding, role changes, contractor management and offboarding arrangements not established. |
| OBS-044 | IGQ-35 | Supplier security requirements, access arrangements, service responsibilities, due diligence, contractual safeguards and ongoing assurance not established. |

## 7. Project evidence records

| Evidence ID | Record | What it supports | What it does not prove |
|---|---|---|---|
| EVD-001 | Project execution blueprint | Project objectives, scope, milestones and evidence-integrity rules | NEXORA operational controls |
| EVD-002 | Asset Inventory v1.0 | Assessment candidate asset list and asset-level documentation | Actual deployed assets or complete inventory |
| EVD-003 | Asset inventory methodology | Inventory structure and identification/classification approach | Organisational approval or implementation |
| EVD-004 | Supporting asset assessment | Project-level classification, CIA, criticality and role mapping | Actual asset-owner appointments or measured impacts |

## 8. Evidence integrity and limitations

- Assessment observations and project artefacts are not equivalent to organisational evidence.
- No operational records (e.g., policies, configurations, tickets, logs, access-review records, backup reports or test results) are asserted to exist or have been reviewed.
- Unknowns remain unknown; later risk scenarios must identify their assumptions and avoid treating missing information as proof of a vulnerability.
- Risk ratings and control mappings are project assessments and must remain traceable to scenarios, assumptions and supporting records.
- This document supports the academic assessment only. It does not claim an implemented ISMS, certification, or ISO/IEC 27001 compliance.
