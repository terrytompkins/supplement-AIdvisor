<!--
Sync Impact Report:
Version change: N/A → 1.0.0 (initial constitution)
Modified principles: N/A (new)
Added sections: Purpose & Scope, Development Approach
Removed sections: N/A
Templates requiring updates:
  ✅ plan-template.md - Constitution Check section aligns with Safety & Compliance principle
  ✅ spec-template.md - No constitution-specific constraints identified
  ✅ tasks-template.md - No constitution-specific task types identified
Follow-up TODOs: None
-->

# Supplement Steward Constitution

## Core Principles

### I. Safety & Compliance (NON-NEGOTIABLE)
This application provides informational guidance only; it is NOT a medical device and does NOT provide medical advice, diagnosis, treatment, or prescription. All claims MUST be cited from reputable sources (NIH ODS, NCCIH, MedlinePlus, FDA). Uncertainty or conflicting evidence MUST be clearly stated. The system MUST NEVER recommend stopping prescribed medication. Sensitive data storage MUST be minimized. Rationale: Legal and ethical compliance is paramount for health-related applications; failure to maintain clear boundaries risks user harm and regulatory violations.

### II. Explainability & Citations
Every decision support output MUST include citations, timestamps, and versioned findings. Rationale: Users need to understand the basis for guidance and verify information independently; explainability builds trust and enables informed decision-making.

### III. Label-First Data Model
Supplement data MUST originate from label information. The system MUST prioritize label extraction accuracy and human verification of extracted data. Rationale: Labels are the authoritative source of product information; starting from labels ensures accuracy and traceability.

### IV. Human Verification
All extracted label data MUST be subject to human review and verification before being used for decision support. Rationale: Automated extraction may contain errors; human verification ensures data quality and safety.

### V. Technical Constraints
The application MUST use Streamlit UI, Python backend, and SQLite persistence (MVP). Label extraction MUST use OpenAI Vision API. Architecture MUST be modular to support future scaling. Rationale: These constraints define the MVP technical stack and ensure consistency across development.

## Purpose & Scope

**Purpose:**
- Maintain a structured inventory of supplements based on label data.
- Provide non-diagnostic decision support around timing, co-usage, and safety considerations.
- Periodically re-evaluate supplements as research and guidance evolve.
- Ensure explainability through citations, timestamps, and versioned findings.

**Non-goals:**
- Not a medical device.
- No diagnosis, treatment, or prescription.
- No personalized dosing recommendations.
- No claims of supplement efficacy beyond cited sources.
- No e-commerce or affiliate functionality.

**Users and Personas:**
- Individual supplement users (5–25 supplements).
- Caregivers managing supplements for others.
- Future: shared templates or "stacks" (non-medical).

**Definition of Done (MVP):**
- User can add supplements from label images.
- User can view an inventory and daily schedule.
- App flags basic co-usage/timing concerns with citations.
- App performs a research freshness check with deltas.

## Development Approach

**Product Principles:**
- Label-first data model.
- Explainability-first UX.
- Human verification of extracted data.
- Incremental automation.

## Governance

This constitution supersedes all other development practices. Amendments require:
1. Documentation of the proposed change and rationale.
2. Review of impact on existing features and templates.
3. Update to version number following semantic versioning:
   - MAJOR: Backward incompatible governance/principle removals or redefinitions.
   - MINOR: New principle/section added or materially expanded guidance.
   - PATCH: Clarifications, wording, typo fixes, non-semantic refinements.
4. Propagation of changes to dependent templates and documentation.
5. Update to LAST_AMENDED_DATE.

All PRs and reviews MUST verify compliance with constitution principles. The Constitution Check gate in plan-template.md MUST be passed before Phase 0 research and re-checked after Phase 1 design. Complexity that violates principles MUST be justified in the Complexity Tracking section.

**Version**: 1.0.0 | **Ratified**: 2025-12-27 | **Last Amended**: 2025-12-27
