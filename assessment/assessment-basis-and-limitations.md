# Milestone 02 — Assessment Basis, Assumptions and Limitations

## Organisational baseline
NEXORA Technologies is a hypothetical India-based software development and IT services company with 35 employees: Software Development (12), IT & Operations (8), and Management, HR, Sales and Support (15). Activities include custom web application development, client application maintenance, database management/support, technical support and IT services.

## Technology baseline
Windows employee endpoints; Ubuntu development/internal servers; cloud-hosted application infrastructure; PostgreSQL databases; GitHub repositories; Microsoft 365 collaboration services.

## Scope
Includes endpoints/IAM, servers, cloud-hosted applications, customer databases/information, source-code repositories, email/collaboration, backup/recovery, monitoring and incident response. Excludes physical security of third-party cloud data centres, provider internal security operations, client infrastructure outside NEXORA control, and detailed source-code reviews of individual client applications. Third-party dependencies remain relevant where they affect NEXORA risk.

## Responsibility assumptions
IT & Operations is assumed responsible for daily security operations, IAM, endpoint/server/cloud configuration, monitoring, vulnerability management, backup/recovery and incident response. Management is assumed responsible for governance, policy/objective approval, resources, assignment of responsibilities and oversight of significant risks. Risk owners assess risks, approve treatments and accept residual risks within authority, escalating beyond authority. These are scenario assumptions, not verified appointments or governance records.

## Location assumptions
Customer information: cloud PostgreSQL. Source code/development artefacts: GitHub. Employee/corporate information: Microsoft 365. Backups: designated backup storage. Exact provider names, regions, data residency and several operational/support/log locations remain unknown. No India-only data residency assumption is made.

## Classification and impact method
Classification levels: Public, Internal, Confidential, Restricted. Backup data is **Inherited**, a handling rule rather than a formal classification level; apply the highest classification represented in its contents. CIA impact and business criticality use project-defined consequence-based scales (Low, Moderate, High, Very High) and are not ISO-prescribed values or risk scores. Backup CIA ratings are provisional and depend on contents.

## Evidence integrity and limitations
- No actual NEXORA interview, site visit, technical inspection, configuration review, vulnerability scan, control test or operational evidence review has occurred.
- Assessment artefacts support the work performed by this project; they do not prove NEXORA controls are implemented or effective.
- A control or procedure being unknown is not evidence that it is absent.
- Service, role or asset identification does not establish control effectiveness.
- No legal applicability or compliance determination is made.
- No ISO 27001 certification or organisational compliance claim is made.
