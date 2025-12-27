# Supplement Steward — spec-kit Command Parameters

This document contains **copy/paste-ready parameters** for the following spec-kit commands:

- `/constitution`
- `/specify`
- `/plan`

Intended for use in **Cursor + GitHub spec-kit** workflows.

---

## /constitution Parameters

**Project name:** Supplement Steward

**One-liner:**  
A Streamlit app that captures a user's supplement label data, checks basic co-usage and timing guidance, and periodically re-checks reputable research sources—providing explainable, citation-backed decision support.

**Purpose**
Maintain a structured inventory of supplements based on label data.
Provide non-diagnostic decision support around timing, co-usage, and safety considerations.
Periodically re-evaluate supplements as research and guidance evolve.
Ensure explainability through citations, timestamps, and versioned findings.

**Non-goals**
Not a medical device.
No diagnosis, treatment, or prescription.
No personalized dosing recommendations.
No claims of supplement efficacy beyond cited sources.
No e-commerce or affiliate functionality.

**Users and Personas**
Individual supplement users (5–25 supplements).
Caregivers managing supplements for others.
Future: shared templates or "stacks" (non-medical).

**Safety & Compliance Principles**
Informational guidance only; no medical advice.
All claims must be cited.
Prefer reputable sources (NIH ODS, NCCIH, MedlinePlus, FDA).
Clearly state uncertainty or conflicting evidence.
Never recommend stopping prescribed medication.
Minimize sensitive data storage.

**Product Principles**
Label-first data model.
Explainability-first UX.
Human verification of extracted data.
Incremental automation.

**Technical Constraints**
Streamlit UI.
Python backend.
SQLite persistence (MVP).
OpenAI Vision API for label extraction.
Modular architecture for future scaling.

**Definition of Done (MVP)**
User can add supplements from label images.
User can view an inventory and daily schedule.
App flags basic co-usage/timing concerns with citations.
App performs a research freshness check with deltas.

---

## /specify Parameters

### Product Goals (MVP)
1. Extract and normalize supplement label data.
2. Generate an editable daily supplement schedule.
3. Detect potential interactions, warnings, and timing issues.
4. Perform periodic research freshness checks.

### Core Features

#### F1: User Supplement Inventory
- Add via image upload or manual entry.
- Track product, ingredients, directions, warnings.
- Search and filter inventory.

#### F2: Label Extraction Service
- Vision-based extraction to structured JSON.
- Confidence scoring and review workflow.
- Store images, raw text, and reviewed data.

#### F3: Scheduling Assistant
- Time buckets: Morning / Midday / Evening / Bedtime.
- With-food / empty-stomach constraints.
- User override support.

#### F4: Interaction & Caution Checker
- Rule-driven engine.
- Severity levels: Info / Caution / High Caution.
- Each finding includes rationale and citations.

#### F5: Research Refresh
- Track last-checked date per ingredient.
- Query reputable sources.
- Summarize changes and maintain changelog.

#### F6: Reporting
- “My Supplement Stack Review” summary.
- Cautions, recency indicators, and discussion prompts.

### Initial Data Model
- User
- Supplement
- SupplementLabel
- Ingredient
- Directions
- Warning
- Rule
- Finding
- ResearchSnapshot

### Key User Stories
- Upload and review label extraction.
- Browse and search supplement inventory.
- Generate and customize daily schedules.
- View flagged cautions with citations.
- Review updated research summaries.

### Non-Functional Requirements
- Explainable outputs.
- Privacy by default.
- Graceful failure and manual overrides.
- Data export/import.

### Out of Scope (MVP)
- Dosing advice.
- Medical diagnosis.
- EHR integrations.
- Barcode scanning.

---

## /plan Parameters

### Milestones
1. Project skeleton and database schema.
2. Streamlit UI for inventory management.
3. Vision-based label extraction pipeline.
4. Scheduling assistant implementation.
5. Rule engine and findings UI.
6. Research refresh workflow.
7. Packaging, exports, and testing.

### Engineering Task Breakdown

**T1: Repository Setup**
- Python project structure.
- Streamlit entrypoint.
- Configuration and secrets management.

**T2: Persistence Layer**
- SQLite schema.
- CRUD operations.
- Simple migration strategy.

**T3: Label Ingestion UI**
- Multi-image upload.
- Image preview and classification.

**T4: Extraction Service**
- OpenAI Vision wrapper.
- Structured JSON schema.
- Confidence and review flow.

**T5: Ingredient Normalization**
- Canonical naming.
- Synonym mapping.

**T6: Scheduling Logic**
- Constraint interpretation.
- Default grouping.
- User overrides.

**T7: Rule Engine**
- Data-driven rules (YAML/JSON).
- Severity and rationale templates.

**T8: Research Refresh**
- Approved source list.
- Snapshot storage.
- Diff and summary generation.

**T9: Export/Import**
- JSON export.
- Validated import.

**T10: Quality & Reliability**
- Unit tests.
- Mocked extraction tests.
- Error handling and logging.

**T11: Security & Privacy**
- Minimize sensitive data.
- Clear data-location disclosures.

### Deliverables
- Working Streamlit MVP.
- Local SQLite database.
- Example rule pack.
- README with disclaimers.

### Risks & Open Questions
- Label variability and OCR accuracy.
- Ingredient synonym normalization.
- Research scope management.
- Medical-advice boundary enforcement.

---

_End of spec-kit parameters._
