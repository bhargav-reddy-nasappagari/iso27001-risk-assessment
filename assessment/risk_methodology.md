# Information Security Risk Assessment Methodology

**Organisation:** NEXORA Technologies (hypothetical)  
**Framework context:** ISO/IEC 27001:2022; risk management guidance informed by ISO/IEC 27005:2022  
**Status:** Project-defined academic method; not an organisationally approved risk policy.

## 1. Purpose and principles

This methodology establishes a repeatable method to identify, analyse, evaluate and document information security risks for the hypothetical NEXORA assessment. It is designed for consistency, traceability and transparent treatment of assumptions.

The numerical model below is a project choice. ISO/IEC 27001 does not prescribe this specific 1–5 multiplication model or these thresholds.

## 2. Risk statement structure

Each risk should be expressed as a scenario:

**Threat event / actor or source** exploiting **a vulnerability, weakness or exposure** affecting **an asset or business process**, resulting in **a defined consequence**.

Where a weakness has not been verified, state it as an uncertainty or assessment gap and avoid presenting it as a confirmed vulnerability. Risk scenarios may be plausible based on the hypothetical environment, but must identify assumptions.

## 3. Analysis dimensions

Each risk is assessed using:
- **Likelihood (L):** estimated plausibility/frequency of the scenario within the defined assessment horizon, considering threat capability/opportunity, exposure and known or assumed safeguards.
- **Impact (I):** consequence if the scenario occurs, considering confidentiality, integrity, availability, customer/service, legal/contractual, operational and reputational dimensions as relevant.
- **Risk score:** L × I, from 1 to 25.

Use one overall impact value per scenario, justified by its material consequence. CIA asset ratings inform impact but are not automatically copied as the risk impact score.

## 4. Likelihood scale

| Rating | Name | Project definition |
|---:|---|---|
| 1 | Rare | Scenario requires unusual conditions; occurrence is considered unlikely in the assessment horizon. |
| 2 | Unlikely | Plausible but not expected; limited opportunity or strong assumed barriers. |
| 3 | Possible | Credible scenario with a reasonable opportunity; occurrence cannot be discounted. |
| 4 | Likely | Exposure or scenario characteristics make occurrence expected or recurring. |
| 5 | Almost Certain | Scenario is expected to occur frequently or is already recurring. |

Likelihood is an assessor estimate, not a statistical probability. If safeguards are unknown, the uncertainty should be documented and ratings should not imply that controls were tested.

## 5. Impact scale

| Rating | Name | Project definition |
|---:|---|---|
| 1 | Insignificant | Negligible disruption or loss; quickly corrected with minimal consequence. |
| 2 | Minor | Limited impact to a small work area or short service interruption; manageable effort. |
| 3 | Moderate | Noticeable operational disruption, limited customer impact, or material remediation effort. |
| 4 | Major | Significant service disruption, customer/contractual impact, sensitive disclosure, or costly recovery. |
| 5 | Severe | Broad or prolonged service impact, major customer harm, highly sensitive compromise, or severe business consequences. |

Impact must be scenario-specific. Do not treat an asset's business criticality as the impact score without explaining the consequence.

## 6. Risk score and evaluation bands

Risk score = Likelihood × Impact.

| Score | Band | Project evaluation |
|---:|---|---|
| 1–4 | Low | Manage through routine safeguards and periodic review; treatment may be proportionate. |
| 5–9 | Moderate | Treatment or documented rationale required; monitor and assign an owner. |
| 10–16 | High | Prioritised treatment planning and management/risk-owner review required. |
| 17–25 | Critical | Urgent treatment planning and escalation to management/risk authority required. |

These are project-defined thresholds, not ISO-prescribed categories. Risk bands indicate prioritisation; they do not automatically determine risk acceptance.

## 7. Risk evaluation and acceptance

Compare each analysed risk with the project evaluation bands and the hypothetical organisation's business context. Formal risk appetite, acceptance criteria, delegated authority and named risk owners are not established in the scenario.

No risk is considered accepted merely because it is recorded or scored. A hypothetical acceptance decision must be attributed to the appropriate risk owner or management authority, with rationale, residual risk and review date. Risks beyond an owner's assumed authority must be escalated.

## 8. Existing controls and evidence

For this Milestone 02 baseline, most operational controls are **unknown / not established**. Do not assign credit for control effectiveness without supporting evidence. A documented responsibility or asset classification is not proof that a technical or operational control is implemented.

The assessment may distinguish:
- **Known scenario feature:** stated in the baseline.
- **Assumed practice/responsibility:** included as a scenario assumption.
- **Assessment gap:** information/evidence not established.
- **Confirmed deficiency:** only where the simulated assessment explicitly demonstrates the deficiency; must not be used to imply a real-world finding.

## 9. Risk treatment

Treatment options:
1. **Modify / mitigate:** reduce likelihood and/or impact through controls.
2. **Avoid:** discontinue or change the activity creating the risk.
3. **Share / transfer:** allocate aspects of risk contractually or through insurance/outsourcing; accountability is not automatically eliminated.
4. **Retain / accept:** retain residual risk through an authorised, documented decision.

Treatment recommendation, implementation owner, target date, residual rating and acceptance authority are to be developed in later milestones. Current risk register entries are preliminary and do not constitute an approved treatment plan.

## 10. Traceability and register requirements

Maintain the relationship:

**Asset → Risk Scenario → Risk Rating → Applicable Control → Assessment Finding → Treatment Recommendation → Evidence Requirement.**

Each register entry should include:
- Risk ID and version/status.
- Asset IDs and business process.
- Threat event, exposure/vulnerability or uncertainty, and consequence.
- Existing safeguards and their evidence status.
- Likelihood and rationale.
- Impact and rationale.
- Score, band and evaluation.
- Proposed risk owner.
- Relevant ISO/IEC 27001:2022 Annex A control references (mapped in a later milestone and validated against the standard).
- Treatment decision/recommendation, residual risk and evidence requirements.
- Assumptions, limitations and review status.

## 11. Limitations

NEXORA is hypothetical. No actual interviews, technical inspections, vulnerability scans, configuration reviews, control tests, supplier reviews, or recovery tests have been conducted. Risk scenarios and ratings are academic estimates based on the stated baseline and documented unknowns. They are not a real risk assessment, audit opinion, certification determination or compliance statement.
