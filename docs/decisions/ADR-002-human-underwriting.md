# ADR-002 — Human Underwriting Authority and Override Governance

**Project:** NHB-AI01
**Status:** Accepted
**Decision Date:** October 2026
**Scope:** Underwriting Decision and Override Governance

## Context

AI-generated credit recommendations may differ from an underwriter's assessment or from applicable lending policy considerations.

The architecture must support controlled human intervention without allowing unauthorized overrides, undocumented decisions, or circumvention of escalation requirements.

## Decision

Final underwriting decisions shall remain under the responsibility of appropriately authorized human decision-makers.

An authorized underwriter may override an AI-generated recommendation only when:

1. A documented justification is provided.
2. Supporting evidence is referenced.
3. Delegated decision authority is validated.
4. Applicable escalation requirements are satisfied.

Overrides meeting predefined escalation criteria shall require supervisory review before authorization.

Where the decision-maker lacks the necessary authority, the case shall be referred to an appropriately authorized decision-maker.

## Rejection and Reassessment

A rejected override shall not be recorded as authorized.

The rejection rationale, decision-maker, and timestamp shall be preserved in the audit trail.

Any revised override proposal shall undergo a new assessment of eligibility, delegated authority, and escalation criteria.

## Rationale

This decision preserves human accountability while introducing explicit safeguards around AI-assisted underwriting.

It separates recommendation generation, eligibility assessment, supervisory review, authority referral, and final authorization.

## Architecture Implications

The decision is represented by:

- BP-AI01-01 — Underwriting Override and Escalation.
- BP-AI01-01A — Assess Override Eligibility.
- Controlled Human Override architecture requirement.
- BIAN Underwriting Service Domain responsibility.
- Regulatory traceability to EBA/GL/2020/06, paragraph 54(d).

## Consequences

**Positive**

- Establishes clear authorization responsibilities.
- Supports controlled supervisory escalation.
- Preserves an auditable decision history.
- Prevents rejected proposals from being treated as authorized decisions.

**Limitations**

- Requires bank-specific authority thresholds and escalation policies.
- Requires operational procedures for evidence retention and supervisory review.
- Does not, by itself, demonstrate regulatory compliance.

## References

- EBA/GL/2020/06, paragraph 54(d)
- ISO/IEC 42001:2023
- BIAN Service Landscape 14.0
- NHB-AI01 Architecture Principles

---

**Decision:** Accepted for NHB-AI01 v1.0 architecture baseline.