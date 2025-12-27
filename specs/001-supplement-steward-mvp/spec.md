# Feature Specification: Supplement Steward MVP

**Feature Branch**: `001-supplement-steward-mvp`  
**Created**: 2025-12-27  
**Status**: Draft  
**Input**: User description: "Product Goals (MVP): Extract and normalize supplement label data. Generate an editable daily supplement schedule. Detect potential interactions, warnings, and timing issues. Perform periodic research freshness checks."

## Clarifications

### Session 2025-12-27

- Q: What is the user model for MVP - single-user or multi-user? → A: Single-user MVP with local data storage (one user per local database instance, no authentication required)
- Q: How is research refresh triggered - automatic periodic or manual user-initiated? → A: Manual trigger only (user must explicitly request research refresh for ingredients)

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Add Supplements from Label Images (Priority: P1)

A user wants to add a supplement to their inventory by uploading a photo of the supplement label. The system extracts information from the image, presents it for review, and the user verifies and saves the supplement data.

**Why this priority**: This is the foundational capability that enables all other features. Without the ability to add supplements, no other functionality can be used. It delivers immediate value by digitizing supplement information from physical labels.

**Independent Test**: Can be fully tested by uploading a supplement label image, reviewing the extracted data, and verifying the supplement appears in the inventory. This delivers value independently by creating a searchable digital record of supplements.

**Acceptance Scenarios**:

1. **Given** a user has a supplement with a label, **When** they upload a photo of the label, **Then** the system extracts structured data (product name, ingredients, directions, warnings) and presents it for review.

2. **Given** extracted label data is displayed, **When** the user reviews and confirms the data is accurate, **Then** the supplement is saved to their inventory with the original image, raw text, and verified data stored.

3. **Given** extracted label data contains errors, **When** the user edits the extracted fields, **Then** the corrected data is saved and the system records that human verification occurred.

4. **Given** a user wants to add a supplement, **When** they choose manual entry instead of image upload, **Then** they can input product name, ingredients, directions, and warnings directly.

5. **Given** label extraction fails or returns low confidence, **When** the system cannot extract data, **Then** the user is prompted to use manual entry and the original image is still stored for reference.

---

### User Story 2 - View Inventory and Generate Daily Schedule (Priority: P2)

A user wants to see all their supplements in one place and organize them into a daily schedule with appropriate timing (morning, midday, evening, bedtime) and food constraints.

**Why this priority**: Once supplements are added, users need to organize and view them. The schedule feature provides immediate practical value by helping users plan their daily supplement intake. This story can work independently if supplements are manually entered.

**Independent Test**: Can be fully tested by viewing the supplement inventory, generating a default schedule based on timing constraints, and customizing the schedule by moving supplements between time buckets. This delivers value by creating a personalized daily supplement routine.

**Acceptance Scenarios**:

1. **Given** a user has supplements in their inventory, **When** they view the inventory page, **Then** they see a list of all supplements with product names, key ingredients, and can search or filter the list.

2. **Given** supplements have timing and food constraints (e.g., "take with food", "empty stomach"), **When** the user generates a daily schedule, **Then** the system automatically groups supplements into appropriate time buckets (Morning, Midday, Evening, Bedtime) respecting constraints.

3. **Given** a generated schedule exists, **When** the user wants to customize it, **Then** they can move supplements between time buckets and the system saves their preferences.

4. **Given** a user views their daily schedule, **When** they see supplements grouped by time, **Then** each supplement shows its timing constraints and food requirements clearly.

5. **Given** a user has supplements without specific timing instructions, **When** the schedule is generated, **Then** the system assigns them to a default time bucket (e.g., Morning) and allows the user to override.

---

### User Story 3 - View Flagged Cautions with Citations (Priority: P3)

A user wants to see potential interactions, warnings, and timing issues for their supplement stack, with clear explanations and citations to reputable sources.

**Why this priority**: Safety is paramount for supplement users. This feature provides decision support by flagging potential concerns, but it can work independently by analyzing supplements that are already in the system. It delivers value by helping users make informed decisions about their supplement combinations.

**Independent Test**: Can be fully tested by having supplements in the inventory, running the interaction checker, and viewing flagged cautions with severity levels, rationale, and citations. This delivers value by identifying potential safety concerns.

**Acceptance Scenarios**:

1. **Given** a user has multiple supplements in their inventory, **When** the system analyzes their supplement stack, **Then** it identifies potential interactions, timing conflicts, or warnings and displays them with severity levels (Info, Caution, High Caution).

2. **Given** a caution is displayed, **When** the user views the details, **Then** they see a clear rationale explaining why the caution was flagged and citations to reputable sources (NIH ODS, NCCIH, MedlinePlus, FDA).

3. **Given** conflicting evidence exists about an interaction, **When** the system flags a caution, **Then** it clearly states the uncertainty and presents both sides with citations.

4. **Given** a user views cautions, **When** they see a High Caution flag, **Then** the system emphasizes that this is informational guidance only and not medical advice, and never recommends stopping prescribed medication.

5. **Given** no interactions or concerns are found, **When** the system completes analysis, **Then** it displays a message confirming no issues were detected for the current supplement stack.

---

### User Story 4 - Review Updated Research Summaries (Priority: P4)

A user wants to see when research about their supplement ingredients was last checked and what changes have occurred in guidance or evidence since the last check.

**Why this priority**: Research evolves, and users benefit from staying current. This feature can work independently by tracking research snapshots for ingredients, even if other features aren't fully implemented. It delivers value by keeping users informed about evolving evidence.

**Independent Test**: Can be fully tested by having supplements with ingredients, running a research refresh, and viewing a summary of changes with timestamps and citations. This delivers value by providing up-to-date information about supplement ingredients.

**Acceptance Scenarios**:

1. **Given** supplements contain specific ingredients, **When** the user requests a research refresh, **Then** the system queries reputable sources (NIH ODS, NCCIH, MedlinePlus, FDA) and stores a snapshot with timestamp.

2. **Given** a previous research snapshot exists for an ingredient, **When** a new refresh is performed, **Then** the system compares the new findings with the previous snapshot and generates a summary of changes.

3. **Given** research changes are detected, **When** the user views the research summary, **Then** they see what changed, when it was last checked, and citations to the sources, with clear indication of new or updated information.

4. **Given** no changes are detected since the last check, **When** the user views research status, **Then** they see the last-checked date and confirmation that no updates were found.

5. **Given** research refresh fails for some ingredients, **When** the system encounters errors, **Then** it gracefully handles the failure, reports which ingredients couldn't be checked, and allows manual refresh retry.

---

### User Story 5 - Generate Supplement Stack Review Report (Priority: P5)

A user wants a comprehensive summary of their supplement stack including all cautions, research freshness indicators, and discussion prompts for healthcare providers.

**Why this priority**: This provides a consolidated view that brings together all other features. While it depends on other stories, it can work independently by generating a report from whatever data exists. It delivers value by creating a shareable summary for discussions with healthcare providers.

**Independent Test**: Can be fully tested by generating a "My Supplement Stack Review" report that includes inventory summary, flagged cautions, research freshness indicators, and discussion prompts. This delivers value by providing a comprehensive overview in one document.

**Acceptance Scenarios**:

1. **Given** a user has supplements, cautions, and research data, **When** they request a supplement stack review, **Then** the system generates a comprehensive report including inventory list, all flagged cautions with citations, and research freshness indicators.

2. **Given** a report is generated, **When** the user views it, **Then** they see discussion prompts suggesting topics to discuss with healthcare providers, clearly marked as informational guidance only.

3. **Given** a user wants to share their supplement information, **When** they export the report, **Then** they receive a document (JSON or formatted text) containing all supplement data, cautions, and research summaries that can be shared or printed.

4. **Given** a report includes outdated research, **When** research freshness is displayed, **Then** the system clearly indicates which ingredients have not been checked recently and prompts the user to refresh research.

5. **Given** a user generates a report, **When** they view cautions in the report, **Then** each caution includes severity level, rationale, citations, and timestamp of when it was generated.

---

### Edge Cases

- What happens when a label image is too blurry or unreadable for extraction?
- How does the system handle supplements with unusual or proprietary ingredient names that don't match standard databases?
- What happens when research sources are temporarily unavailable during a refresh?
- How does the system handle supplements with conflicting timing instructions (e.g., "take with food" but also "take on empty stomach")?
- What happens when a user has 50+ supplements and the schedule becomes too complex?
- How does the system handle supplements with missing or incomplete label information?
- What happens when interaction rules conflict with each other or have different severity levels for the same combination?
- How does the system handle manual entry of supplements that don't have standard ingredient names?
- What happens when research refresh finds contradictory information from different reputable sources?
- How does the system handle export/import when data format changes between versions?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST allow users to upload supplement label images and extract structured data (product name, ingredients, directions, warnings).

- **FR-002**: System MUST provide manual entry as an alternative to image upload for adding supplements.

- **FR-003**: System MUST store original label images, raw extracted text, and verified structured data for each supplement.

- **FR-004**: System MUST require human verification of all extracted label data before it can be used for decision support.

- **FR-005**: System MUST display extracted data with confidence indicators and allow users to edit before saving.

- **FR-006**: System MUST maintain a searchable and filterable inventory of all user supplements.

- **FR-007**: System MUST track product name, ingredients, directions, and warnings for each supplement.

- **FR-008**: System MUST generate a daily supplement schedule organized into time buckets (Morning, Midday, Evening, Bedtime).

- **FR-009**: System MUST respect timing constraints (with-food, empty-stomach) when generating schedules.

- **FR-010**: System MUST allow users to customize schedules by moving supplements between time buckets.

- **FR-011**: System MUST save user schedule preferences and apply them to future schedule generations.

- **FR-012**: System MUST analyze supplement combinations for potential interactions, warnings, and timing issues.

- **FR-013**: System MUST assign severity levels (Info, Caution, High Caution) to each finding.

- **FR-014**: System MUST include rationale and citations from reputable sources (NIH ODS, NCCIH, MedlinePlus, FDA) for every finding.

- **FR-015**: System MUST clearly state uncertainty or conflicting evidence when it exists in cited sources.

- **FR-016**: System MUST track the last-checked date for research on each ingredient.

- **FR-017**: System MUST query reputable sources (NIH ODS, NCCIH, MedlinePlus, FDA) for ingredient research when user explicitly requests a refresh (manual trigger only, no automatic periodic refresh).

- **FR-018**: System MUST compare new research findings with previous snapshots and generate change summaries.

- **FR-019**: System MUST maintain a changelog of research updates with timestamps and citations.

- **FR-020**: System MUST generate a "My Supplement Stack Review" report including inventory, cautions, and research freshness.

- **FR-021**: System MUST include discussion prompts in reports for healthcare provider consultations.

- **FR-022**: System MUST export supplement data in a structured format (JSON or formatted text).

- **FR-023**: System MUST import previously exported supplement data.

- **FR-024**: System MUST display all decision support outputs with citations, timestamps, and versioned findings.

- **FR-025**: System MUST display clear disclaimers that guidance is informational only and not medical advice.

- **FR-026**: System MUST never recommend stopping prescribed medication in any output.

- **FR-027**: System MUST minimize storage of sensitive personal data.

- **FR-028**: System MUST handle extraction failures gracefully and fall back to manual entry.

- **FR-029**: System MUST allow users to retry failed operations (extraction, research refresh).

- **FR-030**: System MUST operate as a single-user application with local data storage (no authentication or multi-user support required for MVP).

### Key Entities *(include if feature involves data)*

- **User**: Represents the single person using the application (MVP is single-user). Attributes: preferences, schedule customizations. Relationships: owns all Supplements in the local database.

- **Supplement**: Represents a supplement product in the user's inventory. Attributes: product name, source (image upload or manual entry), creation date, last modified date. Relationships: has one SupplementLabel, contains multiple Ingredients, has one Directions, has multiple Warnings, appears in schedule time buckets.

- **SupplementLabel**: Represents the original label data for a supplement. Attributes: original image file reference, raw extracted text, extraction confidence score, verification status (pending/verified), verification timestamp. Relationships: belongs to one Supplement.

- **Ingredient**: Represents a specific ingredient in a supplement. Attributes: name (normalized/canonical), amount (if specified on label), unit of measurement. Relationships: belongs to one or more Supplements, has multiple ResearchSnapshots, referenced by multiple Findings.

- **Directions**: Represents usage instructions for a supplement. Attributes: timing instructions (morning/evening/etc.), food constraints (with-food/empty-stomach), frequency, special instructions. Relationships: belongs to one Supplement.

- **Warning**: Represents warnings or cautions listed on a supplement label. Attributes: warning text, severity level (if indicated on label). Relationships: belongs to one Supplement.

- **Rule**: Represents a rule in the interaction checking engine. Attributes: rule type (interaction/timing/contraindication), severity level (Info/Caution/High Caution), condition logic, rationale template, citation sources. Relationships: generates multiple Findings.

- **Finding**: Represents a specific caution or interaction detected for a user's supplement stack. Attributes: severity level, rationale text, citations (list of source URLs), timestamp, version. Relationships: generated by one Rule, references multiple Ingredients or Supplements.

- **ResearchSnapshot**: Represents a point-in-time snapshot of research findings for an ingredient. Attributes: ingredient name, source (NIH ODS/NCCIH/etc.), findings summary, snapshot date, citation URLs. Relationships: belongs to one Ingredient, can be compared with previous snapshots to generate deltas.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Users can successfully add a supplement from a label image in under 3 minutes (including review and verification time).

- **SC-002**: Label extraction accuracy achieves at least 85% correct field extraction (product name, ingredients, directions) before human verification, as measured by user acceptance rate.

- **SC-003**: Users can generate a daily schedule from their inventory in under 30 seconds.

- **SC-004**: The interaction checker analyzes a supplement stack of 25 supplements and generates findings in under 10 seconds.

- **SC-005**: All findings include at least one citation to a reputable source (NIH ODS, NCCIH, MedlinePlus, or FDA).

- **SC-006**: Research refresh completes for 10 ingredients in under 2 minutes.

- **SC-007**: Users can generate a complete supplement stack review report in under 5 seconds.

- **SC-008**: 90% of users successfully complete adding their first supplement (either via image or manual entry) on their first attempt.

- **SC-009**: The system handles extraction failures gracefully, with 100% of failed extractions offering manual entry as a fallback option.

- **SC-010**: All user-facing decision support outputs display citations and disclaimers, achieving 100% compliance with explainability requirements.
