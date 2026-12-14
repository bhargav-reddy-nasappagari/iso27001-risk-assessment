# NEXORA Technologies — Information-Gathering Questionnaire

**Project:** Information Security Risk Assessment and ISO/IEC 27001:2022 Control Mapping  
**Organisation:** NEXORA Technologies (hypothetical)  
**Document ID:** IGQ-01  
**Version:** 1.0  
**Status:** Reviewed and frozen — response population pending  
**Assessment approach:** Academic simulation using explicitly labelled scenario assumptions and simulated evidence

---

## 1. Purpose

This questionnaire defines the information to be gathered about NEXORA's information security practices, responsibilities, technology environment, and operational processes.

Its outputs will support:
- completion of asset ownership and responsibility records;
- identification of existing security practices and potential weaknesses;
- development of realistic threat, vulnerability, and risk scenarios;
- identification of evidence requirements for subsequent control assessment.

This is a questionnaire for a hypothetical organisation. It is not evidence that an interview, audit, technical inspection, or management review has taken place.

## 2. Completion instructions

For each question, record a response using one of these response bases:

| Response basis | Meaning |
|---|---|
| Scenario assumption | A fact deliberately established as part of the hypothetical NEXORA baseline. |
| Simulated observation | A constructed observation for the academic assessment, with its simulation method and limitations documented. |
| Unknown / not established | There is insufficient information to answer. |
| Not applicable | The question does not apply to the defined scope; explain why. |

An unanswered question is not evidence that a control is absent. Do not infer implementation or effectiveness from the existence of a policy, tool, or service.

For each completed response, record the response basis, related Asset IDs, evidence reference (if any), source or simulation method, and limitations.

## 3. Organisational governance and responsibilities

| ID | Information required | Question |
|---|---|---|
| IGQ-01 | Security governance | What information security policies, standards, or procedures are assumed to be established? Who approves and reviews them? |
| IGQ-02 | Roles and accountability | Which roles are accountable for security governance, day-to-day security operations, and business risk decisions? |
| IGQ-03 | Risk ownership | How are information security risks assigned to risk owners? What authority do they have to approve treatment or accept residual risk? |
| IGQ-04 | Asset ownership | Who is accountable for each information asset's business use, classification, access approval, and periodic review? |
| IGQ-05 | Operational custody | Which team operates or maintains hardware, software, and services? How is this responsibility distinguished from asset ownership? |
| IGQ-06 | Security awareness | What security awareness or role-specific training is provided, and how is completion recorded? |

## 4. Asset management and information handling

| ID | Information required | Question |
|---|---|---|
| IGQ-07 | Asset inventory | How are assets identified, recorded, assigned unique identifiers, reviewed, and updated when introduced, changed, or retired? |
| IGQ-08 | Information classification | How are information assets classified, who approves classifications, and how are classification changes reviewed? |
| IGQ-09 | Handling requirements | What handling rules apply to Public, Internal, Confidential, and Restricted information during storage, access, transmission, sharing, printing, retention, and disposal? |
| IGQ-10 | Information locations | Where are customer information, employee information, source code, operational information, logs, and backup data stored or processed? |
| IGQ-11 | Data lifecycle | How are information creation, retention, archival, return, and secure disposal managed? Are retention periods defined by business, contractual, or legal requirements? |

## 5. Identity and access management

| ID | Information required | Question |
|---|---|---|
| IGQ-12 | Identity lifecycle | How are user accounts created, changed, disabled, and removed when employees join, change roles, or leave? |
| IGQ-13 | Access approval | Who approves access to endpoints, servers, databases, cloud resources, GitHub repositories, and Microsoft 365? |
| IGQ-14 | Privileged access | How are administrator accounts and privileged credentials controlled, stored, issued, reviewed, and revoked? |
| IGQ-15 | Authentication | What authentication methods are used? Where is multi-factor authentication required or enforced? |
| IGQ-16 | Access reviews | Are user and privileged access rights periodically reviewed? Who performs the review, and how are exceptions handled? |

## 6. Endpoints, servers, networks, and cloud environment

| ID | Information required | Question |
|---|---|---|
| IGQ-17 | Endpoint security | What security measures are applied to Windows employee endpoints, including configuration baselines, patching, malware protection, encryption, and screen locking? |
| IGQ-18 | Remote working | What requirements apply to remote access, home networks, device security, and handling organisational information outside company premises? |
| IGQ-19 | Server security | How are Ubuntu development and internal servers configured, patched, administered, monitored, and protected? |
| IGQ-20 | Network security | What network components and security boundaries are within NEXORA's administrative control? How are remote access and network changes controlled? |
| IGQ-21 | Cloud responsibilities | How are security responsibilities divided between NEXORA and its cloud provider? How are tenant configuration, workload access, changes, and provider assurance reviewed? |

## 7. Software development, databases, and services

| ID | Information required | Question |
|---|---|---|
| IGQ-22 | Secure development | What security requirements, code review practices, testing, and approval steps are applied during software development and maintenance? |
| IGQ-23 | Repository security | How are GitHub repository access, branch changes, secrets, code contributions, and repository administration controlled? |
| IGQ-24 | Database security | How are PostgreSQL database access, privileged database accounts, configuration changes, backups, and database activity managed? |
| IGQ-25 | Application configuration | How are configuration files, deployment information, API keys, passwords, certificates, and other secrets protected and separated? |
| IGQ-26 | Third-party services | How are GitHub, Microsoft 365, cloud hosting, backup services, and other external dependencies selected, approved, monitored, and reviewed? |

## 8. Backup, logging, and incident management

| ID | Information required | Question |
|---|---|---|
| IGQ-27 | Backup coverage | Which information assets and systems are included in backup arrangements? Who defines and reviews backup scope? |
| IGQ-28 | Backup protection and recovery | How are backup access, integrity, retention, isolation, restoration testing, and recovery objectives managed? |
| IGQ-29 | Logging and monitoring | Which systems generate security logs? How are logs collected, protected, retained, reviewed, and escalated? |
| IGQ-30 | Incident response | How are suspected security incidents reported, assessed, contained, investigated, recovered from, and documented? |
| IGQ-31 | Continuity and recovery | Are business continuity and disaster recovery arrangements defined and tested for critical services? |

## 9. Legal, contractual, and personnel considerations

| ID | Information required | Question |
|---|---|---|
| IGQ-32 | Customer obligations | What contractual security, confidentiality, breach notification, data handling, and service availability obligations apply to customer information and services? |
| IGQ-33 | Privacy and legal requirements | Which legal, regulatory, and privacy requirements apply to personal data processed by NEXORA? How are applicable obligations identified and reviewed? |
| IGQ-34 | Personnel lifecycle | What security checks, confidentiality obligations, onboarding instructions, role changes, and exit procedures apply to employees and relevant contractors? |
| IGQ-35 | Supplier dependencies | Which external providers can access, host, process, or support NEXORA information or systems? What assurance and oversight information is available? |

## 10. Response and evidence record template

Use one record per question. Do not create evidence references unless a corresponding evidence item is documented.

| Field | Entry |
|---|---|
| Question ID | |
| Response | |
| Response basis | Scenario assumption / Simulated observation / Unknown / Not applicable |
| Related Asset ID(s) | |
| Responsible role / information owner | |
| Evidence ID(s) | |
| Source or simulation method | |
| Assessment period / constructed date | |
| Limitations and unresolved details | |
| Follow-up required | Yes / No |

## 11. Evidence integrity rules

1. Do not describe a simulated response as an actual interview or statement from an employee.
2. Do not claim a policy, configuration, log, ticket, access review, backup test, or other record exists unless it is explicitly created as a simulated artefact or supported by a source.
3. Label constructed artefacts as simulated and identify the method used to construct them.
4. Preserve unknowns. Do not invent vendor names, product versions, technical configurations, retention periods, service-level agreements, or legal conclusions.
5. Distinguish a stated process from evidence that it is implemented; distinguish implementation from evidence of operating effectiveness.
6. Record contradictory or incomplete responses as unresolved issues rather than silently reconciling them.

## 12. Expected outputs

After the questionnaire is reviewed and populated with appropriately labelled scenario information, it should support:
- asset ownership and responsibility records;
- a documented baseline of assumed security practices;
- preliminary observations and evidence requirements;
- identification of unknowns requiring further scenario definition;
- threat, vulnerability, and risk scenario development in Milestone 03.

**Current status:** Questionnaire structure reviewed and approved. The questionnaire is frozen as version 1.0. Organisational responses, simulated observations, and supporting evidence records remain pending.
