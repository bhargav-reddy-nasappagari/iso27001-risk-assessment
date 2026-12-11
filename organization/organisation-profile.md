# NEXORA Technologies --- Organisation Profile

**Document ID:** NEX-ORG-001\
**Milestone:** 01 --- Organisation Profiling and Scope Definition\
**Status:** Draft --- hypothetical assessment baseline\
**Version:** 1.0

## 1. Purpose

This document establishes the organisational profile used as the context
for the academic information security risk assessment of NEXORA
Technologies. NEXORA Technologies is a hypothetical organisation; the
profile is constructed for educational purposes and does not describe a
verified real-world entity.

## 2. Organisation overview

  Attribute                  Profile
  -------------------------- ---------------------------------------------
  Organisation name          NEXORA Technologies
  Industry                   Software Development and IT Services
  Location                   India (hypothetical)
  Organisation size          35 employees
  Operating model            Hybrid software development and IT services
  Assessment framework       ISO/IEC 27001:2022
  Risk-management guidance   ISO/IEC 27005:2022

## 3. Business model and activities

NEXORA Technologies develops applications for clients, hosts selected
applications and provides ongoing maintenance and technical support.

Its assumed business activities are:

-   Custom web application and software development.
-   Hosting and operation of selected client applications.
-   Database management and support.
-   Application maintenance.
-   Technical support and IT services.
-   Internal IT and operational management.

The exact division of operational responsibility between NEXORA and its
customers has not yet been established. In particular, responsibility
for cloud administration, production databases and customer-managed
infrastructure remains an open item.

## 4. Organisational structure

The initial employee distribution is:

  Department                            Employees
  ----------------------------------- -----------
  Software Development                         12
  IT and Operations                             8
  Management, HR, Sales and Support            15
  **Total**                                **35**

The third grouping combines several business functions for this initial
profile. More granular role definitions and accountability assignments
may be established during asset ownership and risk assessment
activities.

## 5. Initial technology environment

The following technology baseline is adopted from the project design:

  Area                               Assumed technology
  ---------------------------------- --------------------
  Employee endpoints                 Windows
  Development and internal servers   Ubuntu
  Application infrastructure         Cloud-hosted
  Databases                          PostgreSQL
  Source-code repositories           GitHub
  Collaboration services             Microsoft 365

This is a high-level technology baseline, not a verified configuration
inventory. Specific cloud providers, deployment architectures, network
boundaries, identity platforms, endpoint-management products and
security tools have not yet been identified.

## 6. Information and business processes

The business model indicates that NEXORA may handle or generate the
following information categories:

-   Customer information and database records.
-   Application source code and development artefacts.
-   Application configurations and deployment information.
-   Technical support records and customer communications.
-   Employee and corporate information.
-   Operational records, logs and backups.

These are preliminary information categories. Their owners, sensitivity,
volume, locations, retention requirements and processing
responsibilities will be established during Milestone 02.

## 7. Initial information security context

The assessment will consider the confidentiality, integrity and
availability of information and services.

  -----------------------------------------------------------------------
  Security objective                  Initial relevance
  ----------------------------------- -----------------------------------
  Confidentiality                     Protect customer information,
                                      source code, credentials and
                                      employee information from
                                      unauthorised disclosure.

  Integrity                           Prevent unauthorised or unintended
                                      modification of source code,
                                      application configurations,
                                      databases and business records.

  Availability                        Maintain access to hosted
                                      applications, databases,
                                      development services and supporting
                                      business systems.
  -----------------------------------------------------------------------

These statements identify areas of concern; they are not findings that a
security weakness currently exists.

## 8. Interested parties

The following parties are considered relevant to the initial
organisational context:

  -----------------------------------------------------------------------
  Interested party                    Preliminary information security
                                      expectations
  ----------------------------------- -----------------------------------
  Customers                           Protection of customer information,
                                      dependable services and appropriate
                                      security in software development
                                      and support.

  Employees                           Appropriate access, security
                                      guidance and protection of personal
                                      information.

  Management                          Visibility of information security
                                      risks, accountability and
                                      continuity of business operations.

  IT administrators                   Clear responsibilities and the
                                      resources and procedures needed to
                                      operate systems securely.

  Cloud and technology service        Clearly allocated responsibilities
  providers                           and appropriate service and
                                      security commitments.

  Technology vendors                  Secure and reliable delivery of
                                      products and services, with
                                      appropriate handling of shared
                                      information.

  Regulatory authorities              Compliance with applicable legal
                                      and regulatory obligations.
  -----------------------------------------------------------------------

These expectations are preliminary. Specific contractual, statutory and
regulatory requirements have not yet been identified or validated.

## 9. Assumptions and limitations

1.  NEXORA Technologies is hypothetical and exists solely for this
    academic assessment.
2.  The organisation has 35 employees, distributed as shown in Section
    4.
3.  The organisation develops applications for clients, hosts selected
    applications and provides ongoing maintenance and technical support.
4.  The technology environment is based on the high-level baseline in
    Section 5.
5.  Organisational information, observations and evidence created for
    this project will be hypothetical or simulated and labelled
    accordingly.
6.  No actual site visit, interview, configuration review, penetration
    test or control verification has taken place.
7.  No conclusion about actual control implementation, effectiveness,
    compliance or certification is made by this profile.

## 10. Open items

The following matters remain unresolved and must not be treated as
established facts:

  ---------------------------------------------------------------------------------
  ID                Open item          Why it matters           Planned resolution
  ----------------- ------------------ ------------------------ -------------------
  OI-01             Employee working   Affects endpoint,        Establish a
                    arrangement        remote-access and        documented scenario
                    (office, remote or physical/environmental   before assessing
                    hybrid)            risk scenarios.          related risks.

  OI-02             Cloud ownership    Determines               Define the assumed
                    and administration responsibility           cloud service and
                                       boundaries and           responsibility
                                       privileged access paths. model.

  OI-03             Customer database  Determines data custody, Define which
                    hosting and        access responsibility    databases NEXORA
                    administration     and control boundaries.  operates and which
                                                                remain
                                                                customer-managed.

  OI-04             Security           Determines control       Assign hypothetical
                    responsibilities   owners, escalation and   roles and
                    within the         accountability.          responsibilities.
                    organisation                                

  OI-05             Customer           Affects data-flow        Establish a
                    information        understanding and        hypothetical
                    storage and        potential                data-location model
                    processing         legal/contractual        and identify
                    locations          considerations.          requirements for
                                                                validation.
  ---------------------------------------------------------------------------------

## 11. Review and approval

This document is a draft organisational baseline. It should be reviewed
alongside the assessment scope, interested-party register and
infrastructure diagram. Changes to assumptions must be recorded and
reflected in dependent assessment documents.
