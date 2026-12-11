# NEXORA Technologies --- Information Security Risk Assessment Scope

**Document ID:** NEX-SCP-001\
**Milestone:** 01 --- Organisation Profiling and Scope Definition\
**Status:** Draft --- hypothetical assessment baseline\
**Version:** 1.0

## 1. Purpose

This document defines the proposed boundaries of the academic
information security risk assessment for NEXORA Technologies. It
provides a basis for deciding which organisational activities,
information, people, processes, systems and dependencies will be
considered.

This is an assessment scope for an academic simulation. It is not, by
itself, a declaration of the scope of a certified or operational
Information Security Management System (ISMS).

## 2. Assessment objective

The objective is to identify, analyse, evaluate and propose treatment
for information security risks affecting NEXORA Technologies' business
activities and information assets, using a documented methodology
informed by ISO/IEC 27001:2022 and ISO/IEC 27005:2022.

The assessment will also identify relevant ISO/IEC 27001:2022 Annex A
controls and evaluate assumed control arrangements using clearly
labelled simulated evidence.

## 3. Organisation and business context

NEXORA Technologies is a hypothetical India-based software development
and IT services company with 35 employees. It develops applications for
clients, hosts selected applications and provides ongoing maintenance
and technical support.

The initial technology baseline includes Windows employee endpoints,
Ubuntu development and internal servers, cloud-hosted application
infrastructure, PostgreSQL databases, GitHub repositories and Microsoft
365 collaboration services.

## 4. Proposed scope statement

The assessment covers the people, processes, information assets and
technology infrastructure involved in software development, internal IT
operations, customer information management, cloud-hosted application
services and associated maintenance and technical support activities
performed by NEXORA Technologies.

It considers information security risks to the confidentiality,
integrity and availability of organisational and customer information
across these activities, including relevant interfaces and dependencies
on external service providers.

## 5. In-scope areas

  -----------------------------------------------------------------------
  Area                                Scope coverage
  ----------------------------------- -----------------------------------
  Employee endpoints                  Windows workstations and their use
                                      for organisational activities.

  Identity and access                 User and administrator access to
                                      in-scope systems; detailed identity
                                      architecture remains to be
                                      established.

  Development infrastructure          Ubuntu development and internal
                                      servers.

  Source-code management              GitHub repositories and associated
                                      access and development information.

  Cloud infrastructure                Cloud-hosted applications and
                                      resources operated or administered
                                      by NEXORA, subject to confirmation
                                      of responsibility boundaries.

  Databases                           PostgreSQL databases and customer
                                      information for which NEXORA has an
                                      operational or contractual
                                      responsibility.

  Collaboration                       Microsoft 365 and organisational
                                      information handled through it.

  Backup and recovery                 Backup and recovery arrangements
                                      supporting in-scope information and
                                      services.

  Security operations                 Security monitoring, incident
                                      response and operational security
                                      activities relevant to in-scope
                                      systems.

  Third-party dependencies            Risks arising from cloud and
                                      technology providers where they
                                      affect NEXORA's information,
                                      services or responsibilities.
  -----------------------------------------------------------------------

## 6. Out-of-scope areas

The following are excluded from direct assessment:

-   Physical security operations of third-party cloud provider data
    centres.
-   Internal security operations and control environments of external
    service providers.
-   Client-owned infrastructure outside NEXORA's administrative control.
-   Detailed source-code security reviews of individual client
    applications.

Exclusion from direct assessment does not mean that related dependencies
are ignored. Provider assurance, contractual responsibilities, service
availability, interfaces and shared-responsibility risks remain relevant
where they affect NEXORA.

## 7. Assessment boundaries and dependencies

The boundary between NEXORA-managed and customer-managed environments
has not yet been fully defined. The exact cloud provider, hosting
architecture, database responsibility model, employee working
arrangement and customer data locations are open items.

Until these are clarified, the scope is provisional in those areas. Risk
scenarios must distinguish NEXORA-controlled assets from customer- or
provider-controlled assets and must not attribute administrative
responsibility without an explicit assumption or supporting scenario
evidence.

## 8. Assessment approach

The project will:

1.  Establish organisational context and scope.
2.  Identify and classify relevant information assets and assign
    hypothetical owners.
3.  Identify threats, vulnerabilities, exposures and risk scenarios.
4.  Analyse and evaluate risks using documented likelihood and impact
    criteria.
5.  Map relevant risks to applicable ISO/IEC 27001:2022 Annex A
    controls.
6.  Assess assumed control implementation and evidence limitations.
7.  Develop risk treatment recommendations and estimate residual risk.
8.  Consolidate the results into an assessment report.

The risk-scoring method and acceptance criteria will be defined in the
risk methodology document before risks are scored.

## 9. Evidence and simulation rules

-   All constructed organisational information must be identified as
    hypothetical.
-   Evidence created for the project must be labelled simulated and must
    identify its simulation method and limitations.
-   Simulated evidence must not be represented as an actual record from
    a real organisation.
-   A control must not be described as implemented or effective solely
    because it is included in a hypothetical scenario.
-   Findings must be traceable to an identified risk, control
    expectation and evidence reference or documented evidence
    limitation.

## 10. Limitations

This assessment does not constitute an independent audit, penetration
test, legal opinion, certification assessment or determination of
compliance. No actual organisational systems or records have been
inspected. Conclusions will be limited to the defined hypothetical
scenario, documented assumptions and simulated evidence.

## 11. Open scope decisions

  ------------------------------------------------------------------------
  ID                      Decision required       Impact on scope
  ----------------------- ----------------------- ------------------------
  OI-01                   Employee working        May change endpoint,
                          arrangement             remote-access and
                                                  physical/environmental
                                                  coverage.

  OI-02                   Cloud ownership and     Needed to establish the
                          administration          boundary of NEXORA's
                                                  cloud responsibilities.

  OI-03                   Customer database       Needed to determine
                          responsibility          which databases and
                                                  administrative
                                                  activities are in scope.

  OI-04                   Internal security role  Needed to assign
                          allocation              hypothetical control and
                                                  risk owners.

  OI-05                   Customer information    Needed to understand
                          storage/processing      data flows and identify
                          locations               applicable requirements
                                                  for later review.
  ------------------------------------------------------------------------

## 12. Review and approval

This scope is provisional pending resolution or explicit scenario-based
treatment of the open decisions above. Any material change to the
organisation's activities, technology environment or responsibility
boundaries must trigger a scope review and, where necessary, revision of
dependent registers.
