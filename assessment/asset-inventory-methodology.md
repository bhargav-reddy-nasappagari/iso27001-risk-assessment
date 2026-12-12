# Asset Inventory — Methodology and Usage Notes

**Project:** ISO/IEC 27001:2022 Information Security Risk Assessment  
**Organisation:** NEXORA Technologies (Hypothetical)  
**Milestone:** 02 — Asset Identification and Information Gathering  
**Status:** Initial candidate inventory  
**Related file:** `nexora-asset-inventory.xlsx`

## 1. Purpose

The asset inventory identifies information, hardware, software and service assets relevant to the hypothetical NEXORA Technologies environment. It provides the foundation for subsequent asset classification, ownership assignment, risk identification and risk evaluation.

This is an initial candidate inventory, not a verified inventory of a real organisation. NEXORA is hypothetical, and entries must be interpreted according to the assumptions and limitations recorded in the project documentation.

## 2. Register structure

The workbook contains two worksheets:

- **Asset Inventory:** The working register, with one row per candidate asset.
- **Read Me:** Category definitions, scope-status meanings, evidence limitations and maintenance guidance.

The register contains these fields:

| Field | Description |
|---|---|
| Asset ID | Stable unique identifier used to link this asset to other project registers. |
| Asset Name | Concise name of the asset. |
| Category | Information, Hardware, Software or Service. |
| Description | What the asset represents and its boundaries. |
| Business Purpose | Why the asset is used or maintained by NEXORA. |
| Location | Known or assumed physical/logical location. Unknown details are stated explicitly. |
| Dependencies | Related assets, referenced by Asset ID. |
| Scope Status | In-scope, Third-party dependency or Pending confirmation. Out-of-scope is available for future use if justified. |
| Status / Remarks | Basis, assumptions, unknowns and validation requirements. |

## 3. Asset categories

The four categories follow the project execution blueprint:

- **Information:** Data or information that has value to the organisation, independent of the system or medium used to store it.
- **Hardware:** Physical computing, storage or network equipment.
- **Software:** Operating systems, applications and other software products.
- **Service:** A service or capability delivered internally or by an external provider.

People and processes remain relevant to information gathering, ownership and risk analysis. They are not added as a fifth asset category because the project blueprint specifies four categories.

## 4. Important distinctions

### 4.1 Information versus supporting technology

Information assets are recorded separately from the technology that stores or processes them. For example:

- `INF-01` represents customer information.
- `SW-01` represents PostgreSQL database software.
- `SV-01` represents the cloud hosting service.

These are related assets, not duplicates. Their relationship is recorded in the Dependencies field.

### 4.2 Software versus service

PostgreSQL is classified as Software. Cloud hosting is classified as Service. GitHub and Microsoft 365 are represented as Services because the current project baseline describes them as externally provided repository and collaboration services.

### 4.3 Identity capability versus credentials

`SV-05` represents the identity and access management capability. `INF-09` represents privileged credentials and secrets. The capability used to manage identities must not be conflated with the authentication information used by privileged identities.

### 4.4 Security monitoring capability versus logs

`SW-04` is a candidate software asset for security monitoring tools. `INF-07` represents the system and security log information being generated and analysed. The project scope includes security monitoring, but no specific monitoring product or deployment has yet been established.

## 5. Scope status meanings

- **In-scope:** The asset or capability is within the assessment scope.
- **Third-party dependency:** An externally provided service or provider dependency that remains relevant to NEXORA's risks, interfaces or responsibilities. This status does not mean that the provider's internal operations are being directly assessed.
- **Pending confirmation:** A candidate asset or capability not yet established by the current organisational baseline or agreed assumptions.
- **Out-of-scope:** An item explicitly excluded from direct assessment. Relevant third-party dependencies must not be incorrectly labelled out of scope merely because provider operations are excluded.

## 6. Basis and limitations

The initial organisational baseline in the project blueprint identifies:

- Windows employee endpoints.
- Ubuntu development and internal servers.
- Cloud-hosted application infrastructure.
- PostgreSQL databases.
- GitHub source-code repositories.
- Microsoft 365 collaboration services.

The agreed scenario assumptions additionally establish:

- Hybrid working with approved remote work.
- NEXORA administration of its cloud tenant and application workloads, while the provider manages underlying infrastructure.
- Cloud-hosted PostgreSQL databases administered by NEXORA IT and Operations.
- Customer information in cloud databases, source code in GitHub, corporate information in Microsoft 365 and backups in designated backup storage.
- Separation of operational security, management governance and risk-owner responsibilities.

Other entries, including network equipment and a distinct security monitoring tool, are candidates requiring confirmation. The register deliberately does not invent cloud providers, IAM products, device counts, software versions, storage regions, retention periods or technical configurations.

No actual interviews, site visits, configuration reviews, vulnerability assessments or technical tests are represented by this inventory. Any future simulated responses or observations must be labelled as simulated and include their construction method and limitations.

## 7. Dependencies

Dependencies are initial relationships, expressed through Asset IDs. They help show how a business information asset relies on supporting technology and services.

For example, customer information (`INF-01`) is associated with PostgreSQL (`SW-01`), cloud hosting (`SV-01`), identity and access management (`SV-05`) and backup/recovery (`SV-04`).

These relationships are illustrative and must be refined as the hypothetical architecture, information flows and operational practices are developed. A dependency entry does not, by itself, prove that a specific technical integration or configuration exists.

## 8. Relationship to other project registers

The asset inventory intentionally does not contain:

- Confidentiality, integrity or availability classifications.
- Business criticality ratings.
- Named asset owners or custodians.
- Threats, vulnerabilities or risk scores.
- Control effectiveness conclusions.

These belong in separate deliverables. Each related register must reference the same stable Asset ID to preserve traceability.

## 9. Maintenance rules

1. Keep Asset IDs stable and do not reuse retired identifiers.
2. Add a separate entry only when an asset has a distinct purpose, boundary, responsibility or risk profile.
3. Avoid duplicating information assets and the technology that stores or processes them.
4. Use Asset IDs in dependency references.
5. Preserve unknowns as unknowns; do not replace them with unsupported assumptions.
6. Review all `Pending confirmation` entries during information gathering.
7. Update the register when new scenario information is established and record material changes in the project decision log.
8. Do not assign classifications or risk scores until the relevant methodology and separate registers are ready.

## 10. Completion status

This file represents the **initial asset inventory draft** for Milestone 02. It is not yet the final validated inventory. The next steps are to review candidate entries, refine dependencies and locations, then create the separate asset classification and ownership registers.
