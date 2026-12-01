# AIGov - AI Governance & Data Flow Builder

AIGov is a fully self-contained, browser-based tool for mapping and documenting AI system data flows with inline governance guidance. It is designed for AI governance leads, risk managers, privacy engineers, security architects and compliance teams who need to see how data moves through AI pipelines, identify the regulatory obligations at each touchpoint, find gaps, and produce audit-ready documentation.

No installation. No server. No dependencies. Open the HTML file in any modern browser and start diagramming.

---

## Why This Exists

Regulators and standards bodies now expect organisations that deploy AI systems to keep accurate documentation of how data enters, transforms and leaves their AI pipelines. The EU AI Act requires data governance, technical documentation and automatic logging for high-risk systems (Arts. 10–12). The NIST AI RMF asks teams to map, measure, manage and govern AI risk across the system lifecycle. GDPR requires a data protection impact assessment when AI processing is likely to result in high risk (Art. 35). ISO/IEC 42001 requires an AI management system with risk and impact assessments and a selected set of Annex A controls.

Most diagramming tools are general-purpose. They don't know what a vector store is, they won't flag that an inference response flowing into an automated decision triggers GDPR Art. 22, and they can't tell you which EU AI Act article applies when you place a foundation model on the canvas.

AIGov is built for AI governance documentation. It has governance-aware components, colour-coded data flow types, inline guidance tied to seven frameworks, and an automated review that checks the diagram for common gaps.

---

## What's New in This Version

- **Corrected citations.** All guidance was rewritten and checked against the source texts. The previous version cited many ISO/IEC 42001 controls that don't exist (for example A.6.3.x, A.6.4.x, A.6.7.x) or that mean something else, several wrong NIST AI RMF subcategories, outdated EU AI Act article numbers, and a "5+ years" log retention figure. See [Corrections from the previous version](#corrections-from-the-previous-version).
- **Review tab.** Rule-based checks flag gaps across the whole diagram, ranked High, Medium and Low.
- **Seven frameworks**, each of which can be switched off: EU AI Act, GDPR, ISO/IEC 42001, ISO/IEC 27001, NIST AI RMF (with the Generative AI Profile), OWASP Top 10 for LLM Applications 2025, and Canada.
- **Reference tab** with current EU AI Act deadlines after the Digital Omnibus, and the Canadian regulatory picture.
- **Governance report export** with diagram, findings, component inventory, data flows, boundaries and version history.
- **Per-component fields** for owner, hosting region and contract/DPA status.
- **Three templates** to start from.
- **Guidance for every component, flow and zone.** Previously 17 component types had none.
- **New components:** Data Labelling, Agent Tool / MCP Server, Evaluation / Red Team.
- **Usability:** resizable zones that carry their contents, browser autosave, touch and pen support, keyboard access, a component filter, larger text, and a responsive layout.
- **Bug fixes:** Cancel in the narrative dialog no longer saves; undo of note edits works; SVG/PNG export captures the whole diagram instead of the visible area and no longer renders flows as black filled shapes.

---

## Features

### Interactive Canvas

Place a component by clicking its type in the sidebar, then clicking the canvas. Pressing `Enter` on a sidebar item (keyboard) places it at the centre of the view. Hover or select a placed component to reveal four connection ports (N/S/E/W). Drag from a port to another component to draw a data flow, or use 🔗 Connect mode for a click-click workflow. Flows route automatically on orthogonal paths (L-bends when ports are perpendicular, Z-bends when parallel) and re-route as components move.

Pan by dragging the canvas background. Scroll to zoom between 15% and 400%, toward the cursor; trackpad pinch works too. The ± toolbar buttons (or `+` / `-` keys) zoom at the centre. ⊡ Fit frames all components and zones. Mouse, touch and pen input all work.

Use the filter box at the top of the sidebar to find a component type quickly.

### Undo / Redo

Every change (placing, connecting, moving, resizing, deleting, editing properties, loading a template or file) is recorded in an 80-step history. `Ctrl+Z` undoes and `Ctrl+Y` (or `Ctrl+Shift+Z`) redoes. An amber dot in the toolbar shows changes not yet saved to a file.

### Autosave

Your work is saved to the browser's local storage as you go and restored when you reopen the file in the same browser. This protects against accidental refreshes. It is not a substitute for 💾 Save, which writes a portable `.json` file. Autosave is skipped silently in private windows or where storage is blocked.

### Multi-Select

`Shift`+drag on empty canvas to select all components inside the marquee. `Shift`+click adds or removes individual components. `Ctrl+A` selects all. Selected components move, nudge, copy and delete together.

### Copy, Paste and Duplicate

`Ctrl+C` copies the selected components and the flows between them. `Ctrl+V` pastes with an offset; repeated pastes cascade. `Ctrl+D` or right-click → Duplicate does both in one step.

### Grid Snap

Placement, drag-end and zone resize snap to a 22-pixel grid. Arrow keys nudge the selection by one grid unit (`Shift`+arrow for four). The ⊞ Snap button toggles snapping.

### Inline Label Editing

Double-click a component or zone (or right-click → Rename) to edit its label in place. `Enter` commits, `Escape` cancels, clicking away commits. Long labels are shortened with an ellipsis on the canvas and shown in full on hover.

### Component Properties

Selecting a component shows:

| Field | Purpose |
|---|---|
| Label | Display name |
| EU AI Act classification | Not assessed; Minimal risk; Transparency obligations (Art. 50); High-risk: Annex III use case; High-risk: Annex I product safety; Prohibited practice (Art. 5); GPAI model (Art. 53); GPAI model with systemic risk (Art. 51/55). High-risk, prohibited, GPAI and transparency classes show as a coloured tag on the component. |
| Owner | Accountable team or person (ISO/IEC 42001 A.3.2) |
| Hosting / region | Where the component runs, for data residency and transfer review |
| Contract / DPA status | Shown for external components: Not assessed, In place, In negotiation, Missing, Not applicable |
| Notes | Controls in place, evidence links, open questions |

The panel also lists any Review findings that involve the component, followed by its governance guidance.

Classification belongs to an AI system as a whole. Record it on the component that represents the system or its decision point.

Flows have a type, label and notes, plus a ⇄ Reverse direction button. Zones have a type, custom label and notes, and show how many components they contain.

### Governance Boundary Zones

The **Boundary zones** section of the sidebar lets you draw labelled scope rectangles on the canvas. Zones sit beneath components and flows.

- **Move** a zone by dragging its header. Components and nested zones inside it move with it. Hold `Alt` to move the zone alone.
- **Resize** by dragging the bottom-right corner.
- **Rename** by double-clicking; **delete** with right-click or `Delete`.
- Nested zones always stay clickable on top of larger ones.
- A click without a drag draws a default-sized zone.

| Zone | Colour | Governance context |
|---|---|---|
| High-Risk AI System | Red | EU AI Act Art. 6 and Annexes I/III; Arts. 9–15 and 17 requirements; Art. 43 conformity assessment and Art. 49 registration; Art. 26 deployer duties and Art. 27 fundamental rights impact assessment. ISO/IEC 42001 Clauses 6.1.2–6.1.4 and 8.2–8.4; A.5.2–A.5.5. NIST MAP 5.1. Canada: OSFI E-23, TBS Directive on Automated Decision-Making |
| Personal Data Zone | Orange | GDPR Art. 35 DPIA, Art. 25 data protection by design. ISO/IEC 42001 A.5.4 (pair with ISO/IEC 27701). Québec Law 25 s. 3.3 privacy impact assessment; PIPEDA Principle 4.7 |
| Trust Boundary | Indigo | OWASP LLM01 (prompt injection from anything crossing in). ISO/IEC 27001 A.8.20, A.8.22. EU AI Act Art. 15(5). NIST MEASURE 2.7. ISO/IEC 42001 A.4.5 |
| Third-Party / External | Purple | ISO/IEC 42001 A.10.2, A.10.3. NIST GOVERN 6.1–6.2. ISO/IEC 27001 A.5.19–A.5.22. GDPR Art. 28. OWASP LLM03. EU AI Act Art. 25(4) |
| Human Oversight Zone | Green | EU AI Act Arts. 14, 26(2), 4. ISO/IEC 42001 A.3.2, A.4.6, A.9.2. NIST GOVERN 3.2, MAP 3.5 |

Components placed inside a Third-Party / External zone are treated as external by the Review checks.

### Governance-Aware Components (40 types)

| Category | Components |
|---|---|
| Data Sources | End User / Data Subject, Enterprise Data Store, Public / Scraped Data, Third-Party Data, Real-time Stream, Synthetic Data |
| AI Pipeline | Data Ingestion, Data Preprocessor, Data Labelling, Feature Store, Training Pipeline, Fine-tuning Pipeline, Vector DB / RAG Store, Model Registry |
| Models | Foundation Model / LLM, Custom Trained Model, 3rd-Party Model API, Embedding Model, AI Agent / Orchestrator, Agent Tool / MCP Server |
| Applications | Application / UI, API Consumer, Automated Decision, Human-in-the-Loop, Output Guardrail |
| Governance | Content Moderation, Bias / Fairness Monitor, PII Detector / Redactor, Explainability Module, Evaluation / Red Team, Audit Log, Model Monitor, Access Control / IAM |
| Infrastructure | API Gateway, GPU / TPU Cluster, Model Serving |
| External | Model Provider (ext.), Data Provider (ext.), Regulator / Auditor, Cloud Infrastructure |

The **Automated Decision** component renders in red because it is usually the highest-risk element in a deployment.

### Data Flow Types

Each flow has a type that sets its colour, line pattern and guidance. Every type has a distinct hue and dash pattern so diagrams stay readable in greyscale and for colour-blind readers. The on-canvas legend lists only the types in use and can be collapsed.

| Type | Colour | Pattern | Governance notes |
|---|---|---|---|
| PII / Personal Data | Red | Long dash | GDPR Arts. 5(1)(c), 6, 9, 32, 44–46. ISO/IEC 27001 A.5.14, A.8.24. OWASP LLM02. PIPEDA 4.4, 4.7; Law 25 s. 17 |
| Sensitive / Confidential | Orange | Short dash | ISO/IEC 27001 A.5.12–A.5.14, A.8.24. OWASP LLM02. Reclassify as PII if special-category data |
| Anonymised / Pseudonymised | Green | Solid | GDPR Recital 26: pseudonymised data stays personal for anyone able to re-identify it (CJEU C-413/23 P, 2025). ISO/IEC 27001 A.8.11. NIST MEASURE 2.10. Law 25 s. 23 |
| Training Data | Blue | Solid | EU AI Act Arts. 10, 53(1)(c)–(d). ISO/IEC 42001 A.7.2, A.7.4, A.7.5. GDPR Arts. 5(1)(b), 6. OWASP LLM04 |
| Inference Request | Purple | Solid | OWASP LLM01, LLM10. Extra warning when the source is a personal-data source |
| Inference Response | Magenta | Solid | OWASP LLM05, LLM09, LLM02. Extra warning when it feeds an Automated Decision |
| Model Weights / Artifacts | Stone | Dash-dot | EU AI Act Arts. 15(5), 55(1)(d). OWASP LLM03, LLM04. ISO/IEC 42001 A.6.2.5. ISO/IEC 27001 A.8.24, A.8.32 |
| Audit Log | Slate | Dotted | EU AI Act Arts. 12, 19, 26(6) (at least six months). ISO/IEC 42001 A.6.2.8. ISO/IEC 27001 A.8.15 |
| Feedback / RLHF | Teal | Solid | GDPR Arts. 5(1)(b), 6, 13, 21. EU AI Act Art. 15(4) (biased feedback loops). OWASP LLM04. ISO/IEC 42001 A.7.2, A.7.3 |
| Human Review | Amber | Dash-dot-dot | EU AI Act Arts. 14, 26(2). GDPR Art. 22(3). ISO/IEC 42001 A.9.2. NIST MAP 3.5 |
| API Call (External) | Dark blue | Long dash | GDPR Arts. 28, 44–46. ISO/IEC 27001 A.5.14, A.5.19. ISO/IEC 42001 A.10.3. NIST GOVERN 6.2. PIPEDA 4.1.3 |
| Unclassified Flow | Grey | Solid | Default for new flows. The Review tab lists any left unclassified |

Context-specific warnings appear in the Properties panel when:
- an Inference Request starts at an end user or data source (confirm redaction before the model);
- an Inference Response feeds an Automated Decision (GDPR Art. 22, EU AI Act Art. 14);
- a PII or Sensitive flow goes to an external component (processor contract and transfers).

### Inline Governance Guidance

Selecting a component, flow or zone shows a short summary and a list of references. Each reference has a framework chip, the specific article or control, and a plain-language action. Text in the panel can be selected and copied.

| Component | Key references |
|---|---|
| End User / Data Subject | EU AI Act Arts. 50(1), 86. GDPR Arts. 13–14, 22. ISO/IEC 42001 A.8.2, A.5.4. NIST MANAGE 4.1. Law 25 s. 12.1; PIPEDA 4.3 and Bill C-36 |
| Enterprise Data Store | GDPR Arts. 5(1)(b), 6. ISO/IEC 42001 A.7.3, A.7.5, A.4.3. ISO/IEC 27001 A.5.12. OWASP LLM02. PIPEDA 4.5 |
| Public / Scraped Data | EU AI Act Art. 53(1)(c)–(d). GDPR Arts. 6, 14. ISO/IEC 42001 A.7.4, A.7.5. NIST GOVERN 6.1. OWASP LLM04. OPC data-scraping statements |
| Third-Party Data | GDPR Arts. 6, 14. ISO/IEC 42001 A.7.3, A.10.3. NIST MAP 4.1. OWASP LLM04. PIPEDA 4.3 |
| Real-time Stream | ISO/IEC 42001 A.7.4. NIST MEASURE 2.4. GDPR Art. 5(1)(c), (e). OWASP LLM04 |
| Synthetic Data | EU AI Act Art. 10(3), 10(5)(a). GDPR Recital 26. ISO/IEC 42001 A.7.5, A.7.4. NIST MEASURE 2.11 |
| Data Ingestion | EU AI Act Art. 10(2)(b). ISO/IEC 42001 A.7.3, A.7.5. OWASP LLM04. ISO/IEC 27001 A.8.12 |
| Data Preprocessor | EU AI Act Art. 10(2)(c), (f)–(g). ISO/IEC 42001 A.7.6. GDPR Arts. 25, 32 |
| Data Labelling | EU AI Act Art. 10(2)(c). ISO/IEC 42001 A.7.6, A.4.6, A.10.3. GDPR Art. 28. NIST MEASURE 2.11 |
| Feature Store | GDPR Arts. 5(1)(e), 17. ISO/IEC 42001 A.7.5. ISO/IEC 27001 A.5.15 |
| Training Pipeline | EU AI Act Arts. 10, 53(1)(a), (d). GDPR Arts. 6, 9. ISO/IEC 42001 A.6.2.3, A.7.2, A.4.5. NIST MEASURE 2.11, 2.12. OWASP LLM04 |
| Fine-tuning Pipeline | EU AI Act Art. 25(1); Art. 53 and the Commission's GPAI guidelines (one-third compute threshold). ISO/IEC 42001 A.6.2.4, A.7.2, A.7.3. GDPR Arts. 5(1)(b), 6. OWASP LLM03, LLM04 |
| Vector DB / RAG Store | OWASP LLM08, LLM01. GDPR Art. 17. ISO/IEC 42001 A.7.4, A.7.5. ISO/IEC 27001 A.5.15, A.8.10. PIPEDA 4.5.3 |
| Model Registry | ISO/IEC 42001 A.6.2.5, A.6.2.7. EU AI Act Arts. 11, 18 (10-year retention). NIST GOVERN 1.6. OWASP LLM03. ISO/IEC 27001 A.8.32. OSFI E-23 |
| Foundation Model / LLM | EU AI Act Arts. 53, 51, 55. ISO/IEC 42001 A.6.2.2, A.9.4, A.6.2.4. NIST AI 600-1. OWASP LLM01, LLM07, LLM09, LLM10 |
| Custom Trained Model | EU AI Act Arts. 9, 11, 15. ISO/IEC 42001 A.6.2.3, A.6.2.4, A.5.2. NIST MAP 1.1, MEASURE 2.5, 2.11. OSFI E-23 |
| 3rd-Party Model API | EU AI Act Arts. 25, 26. GDPR Arts. 28, 44–46. ISO/IEC 42001 A.10.2, A.10.3. NIST GOVERN 6.1–6.2, MANAGE 3.2. OWASP LLM03. PIPEDA 4.1.3; Law 25 s. 17 |
| Embedding Model | OWASP LLM08. GDPR Art. 4(1). ISO/IEC 42001 A.6.2.4, A.10.3 |
| AI Agent / Orchestrator | OWASP LLM06, LLM01. EU AI Act Art. 14(4)(e) (stop mechanism). NIST MAP 3.5, MANAGE 2.4. ISO/IEC 42001 A.6.2.8, A.9.4. ISO/IEC 27001 A.5.15, A.8.2 |
| Agent Tool / MCP Server | OWASP LLM06, LLM03, LLM01. ISO/IEC 42001 A.10.3, A.6.2.8. ISO/IEC 27001 A.8.2, A.5.15 |
| Application / UI | EU AI Act Art. 50(1), (2), (4). ISO/IEC 42001 A.8.2, A.9.4. OWASP LLM05. NIST MEASURE 2.8 |
| API Consumer | ISO/IEC 42001 A.10.4. EU AI Act Arts. 13, 25. OWASP LLM10. ISO/IEC 27001 A.8.5 |
| Automated Decision | GDPR Arts. 22, 15(1)(h), 35. EU AI Act Annex III, Arts. 14, 27, 86. ISO/IEC 42001 A.5.2–A.5.4, A.9.2. NIST MAP 3.5, MANAGE 4.1. Law 25 s. 12.1; TBS Directive on Automated Decision-Making |
| Human-in-the-Loop | EU AI Act Arts. 14(4), 26(2), 4. GDPR Art. 22 (meaningful involvement). ISO/IEC 42001 A.3.2, A.4.6, A.9.2. NIST GOVERN 3.2, MAP 3.5 |
| Output Guardrail | OWASP LLM05, LLM02, LLM09. ISO/IEC 42001 A.6.2.4, A.6.2.6. NIST MEASURE 2.6, 2.7 |
| Content Moderation | OWASP LLM01. NIST MEASURE 2.11. ISO/IEC 42001 A.6.2.6. EU AI Act Art. 15 |
| Bias / Fairness Monitor | EU AI Act Arts. 10(2)(f)–(g), 10(5), 4a. NIST MEASURE 2.11. ISO/IEC 42001 A.5.4, A.6.2.4. GDPR Art. 9. Canadian human rights law |
| PII Detector / Redactor | GDPR Arts. 25, 32. ISO/IEC 27001 A.8.11, A.8.12. OWASP LLM02. ISO/IEC 42001 A.7.6. PIPEDA 4.7 |
| Explainability Module | EU AI Act Arts. 13, 86. GDPR Arts. 13(2)(f), 15(1)(h). NIST MEASURE 2.9. ISO/IEC 42001 A.8.2. Law 25 s. 12.1; TBS Directive on Automated Decision-Making |
| Evaluation / Red Team | EU AI Act Arts. 9(6)–(8), 55(1)(a). ISO/IEC 42001 A.6.2.4. NIST MEASURE 2.13, AI 600-1. OWASP LLM01–LLM10; MITRE ATLAS |
| Audit Log | EU AI Act Arts. 12, 19, 26(6). ISO/IEC 42001 A.6.2.8. ISO/IEC 27001 A.8.15, A.8.17. GDPR Art. 5(1)(c), (e). OWASP LLM02 |
| Model Monitor | EU AI Act Arts. 72, 73. ISO/IEC 42001 A.6.2.6, A.8.4. NIST MEASURE 2.4, MANAGE 4.1. OWASP LLM10 |
| Access Control / IAM | ISO/IEC 27001 A.5.15, A.5.18, A.8.2, A.8.5. EU AI Act Art. 15(5). NIST MEASURE 2.7. OWASP LLM06. ISO/IEC 42001 A.4.5 |
| API Gateway | OWASP LLM10, LLM01. ISO/IEC 27001 A.8.20, A.8.16. NIST MEASURE 2.7 |
| GPU / TPU Cluster | ISO/IEC 42001 A.4.5. EU AI Act Art. 51, Annex XI. NIST MEASURE 2.12. ISO/IEC 27001 A.8.9 |
| Model Serving | ISO/IEC 42001 A.6.2.5, A.6.2.6. EU AI Act Art. 15(4). NIST MANAGE 2.4. ISO/IEC 27001 A.8.14, A.8.32 |
| Model Provider (ext.) | EU AI Act Art. 25(4). GDPR Arts. 28, 44–46. ISO/IEC 42001 A.10.2, A.10.3. ISO/IEC 27001 A.5.19–A.5.23. NIST GOVERN 6.1–6.2, MANAGE 3.1. PIPEDA 4.1.3; Law 25 s. 17 |
| Data Provider (ext.) | EU AI Act Art. 10, Annex IV(2)(d). ISO/IEC 42001 A.7.5, A.10.3. NIST MAP 4.1, GOVERN 6.1. GDPR Art. 14 |
| Regulator / Auditor | EU AI Act Arts. 43, 49, 99. GDPR Art. 83. ISO/IEC 42001 A.8.3, A.8.5. NIST GOVERN 1.1. OPC, Québec CAI, OSFI |
| Cloud Infrastructure | ISO/IEC 27001 A.5.23. GDPR Arts. 28, 44–46. ISO/IEC 42001 A.10.3, A.4.5. Law 25 s. 17 |

### Frameworks Menu

⚖️ Frameworks lets you choose which frameworks the guidance, findings and report cite. Your choice is remembered in the browser.

| Chip | Covers |
|---|---|
| EU AI Act | Regulation (EU) 2024/1689, as amended by the Digital Omnibus on AI (Regulation (EU) 2026/1744) |
| GDPR | EU/UK General Data Protection Regulation |
| ISO/IEC 42001 | AI management system, 2023 edition, Annex A controls A.2–A.10 |
| ISO/IEC 27001 | Information security, 2022 edition Annex A |
| NIST AI RMF | AI RMF 1.0 (NIST AI 100-1) and the Generative AI Profile (NIST AI 600-1) |
| OWASP LLM | OWASP Top 10 for LLM Applications 2025 (LLM01–LLM10) |
| Canada | PIPEDA, Québec Law 25, the federal Directive on Automated Decision-Making, OSFI Guideline E-23, Bill C-36 |

### Review Tab

🔎 Review runs automatic checks over the whole diagram whenever it changes. The toolbar badge shows the number of findings and turns red or amber when high or medium findings exist. Components with high or medium findings show a numbered badge on the canvas.

Click a finding to select and centre the components involved. The tab also has a component inventory; clicking an entry selects that component. This doubles as keyboard-accessible navigation for the diagram.

| Severity | Check |
|---|---|
| High | A component is classified as a prohibited practice (EU AI Act Art. 5) |
| High | A PII flow goes from an internal component to an external party |
| High | An Automated Decision has no human review path (no Human-in-the-Loop link, Human Review flow, or Human Oversight zone) |
| High | A high-risk system (High-Risk zone or high-risk classification) has no human oversight anywhere in the diagram |
| High | A high-risk system has no Audit Log or audit flows |
| Medium | A high-risk system has no Model Monitor (post-market monitoring) |
| Medium | An AI agent has no human approval step |
| Medium | An AI agent has no access control shown |
| Medium | Generative models are present with no Output Guardrail or Content Moderation |
| Medium | Models are present with no Model Monitor |
| Medium | Personal data, or end-user feedback, flows into training, fine-tuning or labelling |
| Medium | Personal data flows into a vector store, embedding model or feature store |
| Medium | An external component's contract/DPA status is "Missing" |
| Low | An external component's contract status hasn't been recorded |
| Low | End users interact with a generative model (Art. 50 disclosure reminder) |
| Low | A component is classified as a systemic-risk GPAI model |
| Low | Flows are still unclassified |
| Low | Components are unconnected |
| Low | Internal components have no owner |
| Low | The system's intended purpose hasn't been documented |

Findings prompt review. They do not replace a risk assessment, impact assessment, DPIA or conformity assessment.

### Reference Tab

The Reference tab gives:
- **EU AI Act key dates**, reflecting the Digital Omnibus:

  | Date | What applies |
  |---|---|
  | 2 Feb 2025 | Prohibited practices (Art. 5) and AI literacy (Art. 4); the Omnibus softened Art. 4 to "take measures to support" literacy |
  | 2 Aug 2025 | GPAI model obligations (Arts. 53–55), governance and penalties |
  | 2 Aug 2026 | Transparency obligations (Art. 50); generative systems already on the market have until 2 Dec 2026 for Art. 50(2) marking |
  | 2 Dec 2027 | High-risk obligations for Annex III use cases (moved from 2 Aug 2026) |
  | 2 Aug 2028 | High-risk obligations for AI in Annex I regulated products |

- **Canada:**
  - There is no federal AI statute in force. AIDA (Bill C-27) died in January 2025.
  - Bill C-36 (Protecting Privacy and Consumer Data Act, tabled 15 June 2026) would replace PIPEDA Part 1 and require disclosure of automated decision systems.
  - In force now: PIPEDA, Québec Law 25, the TBS Directive on Automated Decision-Making, and OSFI E-23 (effective 1 May 2027).
- **Framework descriptions and links** to the official sources.

Check dates against the Official Journal and Bill C-36's status before relying on them.

### Templates

＋ New offers a blank canvas or one of three templates. Each one is deliberately incomplete so the Review tab has something to show.

| Template | Shows |
|---|---|
| LLM triage with automated decision | PII redaction before an external LLM, output guardrail, high-risk decision engine, human review, audit log. This is also the sample loaded on first use. |
| RAG knowledge assistant | Enterprise documents, indexer, embeddings, vector store, AI gateway, hosted LLM, grounding and DLP check, prompt log, SSO |
| Agentic workflow with tools | Invoice agent calling MCP tools and an external LLM, scoped agent identity, finance approver in an oversight zone, action log |

Loading a template or file can be undone.

### System Details and Version Control

📝 System opens a dialog for:
- the system name;
- the accountable owner;
- the intended purpose and context of use (ISO/IEC 42001 A.9.4, NIST MAP 1.1, EU AI Act Art. 13);
- a free-text narrative;
- the current version and a version history table.

Changes apply only when you press Save; Cancel or `Escape` discards them. The system name is used in the browser tab, file names and report title.

### Save and Load

💾 Save writes a `.json` file named after the system and version. It preserves every component, field, zone, flow, the canvas position and the system details. The file is human-readable and version-controllable.

📂 Open loads a saved file. Files from the previous version of AIGov load too:
- legacy risk classifications ("High Risk (EU AI Act)", "Unacceptable Risk" and so on) are mapped to the new values;
- unknown flow types become Unclassified;
- missing fields get defaults;
- flows pointing to missing components are skipped and reported, rather than blocking the whole file.

An unknown component type stops the load with a clear message, and the current diagram is left untouched.

### Export

⬇ Export offers:

- **Governance report.** Opens a printable page with the system name, version, owner and selected frameworks, then:
  - the intended purpose and narrative;
  - the full diagram;
  - the review findings with references;
  - a component inventory (type, classification, owner, hosting, contract status, zones, notes);
  - the data flows, boundaries and version history.

  Use Print → Save as PDF. If pop-ups are blocked, the report downloads as an HTML file instead.
- **SVG.** The whole diagram (not just the visible area) with a legend of the flow and zone types used. Interactive elements are stripped.
- **PNG.** The same image at 2× resolution.
- **Diagram data (.json).** Same as Save.

---

## Usage

### Quickstart

1. Download `AIGov.html`.
2. Open it in Chrome, Firefox, Edge or Safari.
3. A sample diagram loads (or your last session, if you've used it before in this browser).
4. Open the 🔎 Review tab to see what the sample flags.
5. Choose ＋ New for a blank canvas or another template.

### Building a Diagram

1. **Describe the system.** Open 📝 System and record the name, owner and intended purpose.
2. **Draw the boundaries.** From **Boundary zones** in the sidebar:
   - a Trust Boundary for your internal perimeter;
   - a Personal Data Zone where personal data is processed;
   - a High-Risk AI System zone around automated decision components;
   - a Third-Party / External zone for vendor components.
3. **Place components** inside the zones. For each one, set the owner and hosting region. For external components, set the contract/DPA status. Set the EU AI Act classification on the component that represents the system or its decision point.
4. **Connect components** by dragging between ports. Select each new flow (the Properties panel opens on it) and set its type and label to say what data moves.
5. **Work through the Review tab** until the remaining findings are ones you have consciously accepted. Record your reasoning in notes.
6. **Add a version entry** and export the governance report.

### Documenting High-Risk AI Systems

For systems that are high-risk under EU AI Act Annex III (for example credit scoring, employment and worker management, access to essential services, education, certain biometric uses, critical infrastructure, law enforcement):

1. Draw a **High-Risk AI System** zone around the in-scope components.
2. Set the classification to **High-risk: Annex III use case** on the decision component.
3. Connect every **Automated Decision** to a **Human-in-the-Loop** with a Human Review flow.
4. Add an **Audit Log** receiving flows from decision-making components. Logs must be kept at least six months (Arts. 19, 26(6)).
5. Add a **Model Monitor** for post-market monitoring and serious-incident reporting (Arts. 72, 73).
6. Add a **Bias / Fairness Monitor** and an **Evaluation / Red Team** component.
7. Use the narrative to record the conformity assessment route (Art. 43), whether a fundamental rights impact assessment is required (Art. 27), and the technical documentation plan (Art. 11, Annex IV).

For deployments that affect people in Québec, also confirm the Law 25 s. 12.1 notice and review process. For federal institutions, complete the Algorithmic Impact Assessment under the Directive on Automated Decision-Making.

### Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+Z` | Undo |
| `Ctrl+Y` / `Ctrl+Shift+Z` | Redo |
| `Ctrl+S` | Save diagram (.json) |
| `Ctrl+O` | Open diagram |
| `Ctrl+C` | Copy selected components and the flows between them |
| `Ctrl+V` | Paste |
| `Ctrl+D` | Duplicate selection |
| `Ctrl+A` | Select all components |
| `Delete` / `Backspace` | Delete selected item(s) |
| Arrow keys | Nudge selected component(s) or zone by one grid unit (`Shift` for four) |
| `+` / `-` | Zoom in / out |
| `Escape` | Close menu, cancel active mode, deselect |
| `Shift+click` | Add or remove a component from the selection |
| `Shift+drag` on canvas | Box select |
| `Alt+drag` zone header | Move the zone without its contents |
| `Enter` on a sidebar item | Place that component at the centre of the view |

---

## Technical Notes

AIGov is a single HTML file (about 2,150 lines) with no external dependencies. It makes no network requests.

**Rendering.** The canvas is SVG with a pan/zoom viewport transform. Zones, edges and nodes render in separate layers, so zones always sit beneath flows and components. Zones are ordered largest first so nested zones stay clickable. Long labels are fitted with `getComputedTextLength()` and an ellipsis.

**Input.** Pointer Events handle mouse, touch and pen, with move and release tracked on the window so drags finish cleanly even outside the canvas. The canvas uses `touch-action: none`.

**Edge routing.** Paths are orthogonal and computed from the source and target port directions: an L-bend when ports are perpendicular, a Z-bend through the midpoint when they face the same axis. Label backgrounds are sized from the measured text width.

**Guidance data.** Guidance is structured data (`G.node`, `G.edge`, `G.zone`). Each entry has a level, a summary, and references as `[framework, reference, text]`. To add or update a citation, edit one array entry.

**Review engine.** `computeFindings()` evaluates the rules against the current graph, zone membership (component centre inside the zone) and component fields. It is debounced and re-runs after every change.

**History.** The structural state (nodes, edges, zones) is JSON-serialised into an 80-entry stack before each change. Drags record a snapshot at the start and commit it only after at least 3px of movement, so plain clicks don't create history entries.

**Persistence.** Autosave writes to `localStorage` 400 ms after a change and on page unload, with every access wrapped in try/catch. Saved files carry `app: "AIGov"` and `schema: 2`. Loading runs through `normalise()`, which validates, migrates and fills defaults before any state changes.

**Export.** The SVG clone is cropped to the content's bounding box, has interactive elements removed, and gets explicit presentation attributes so it renders the same outside the app. PNG renders at 2× via Canvas. The report is generated HTML with every user-entered value escaped. Blob URLs are revoked after download.

**Accessibility.**
- Toolbar, sidebar and menus use real buttons with accessible names.
- The tab panel and the modal dialog have proper ARIA roles; the dialog traps focus and closes on `Escape`.
- Focus outlines are visible.
- Flow types differ by line pattern as well as colour.
- The Review tab's inventory provides keyboard navigation to every component.
- Reduced-motion preferences are respected.

**Responsive layout.** Below 980px wide, the sidebar and side panel become overlays (☰ opens the components list), and the toolbar scrolls horizontally. Below 1280px, toolbar buttons show icons only. The tool is designed for desktop and tablet; phones can view and make light edits.

Tested in Chromium (desktop and mobile emulation). It uses only standard APIs supported by current Chrome, Firefox, Edge and Safari.

---

## Governance Framework Context

AIGov supports documentation for the frameworks below. Diagrams should be reviewed by qualified practitioners as part of a formal governance programme.

### EU AI Act (Regulation (EU) 2024/1689, amended by Regulation (EU) 2026/1744)

| Article | Obligation |
|---|---|
| Art. 4 | AI literacy. Since the Digital Omnibus, providers and deployers "take measures to support" literacy |
| Art. 4a | Processing special-category data for bias detection and correction, where strictly necessary and with safeguards (added by the Digital Omnibus) |
| Art. 5 | Prohibited practices, including manipulative techniques, social scoring, untargeted facial image scraping, emotion recognition at work and in education, and real-time remote biometric identification for law enforcement in public spaces (with narrow exceptions) |
| Art. 6 + Annexes I and III | Classification of high-risk AI systems |
| Art. 9 | Risk management system for high-risk AI, including testing (9(6)–(8)) |
| Art. 10 | Data and data governance: relevant, sufficiently representative and, as far as possible, error-free and complete data; bias examination |
| Art. 11 + Annex IV | Technical documentation (a simplified form is available to SMEs and small mid-caps) |
| Art. 12 | Automatic recording of events (logging) over the system's lifetime |
| Art. 13 | Transparency and instructions for use for deployers |
| Art. 14 | Human oversight, including the ability to override and to stop the system (14(4)) |
| Art. 15 | Accuracy, robustness and cybersecurity, including resistance to data and model poisoning (15(5)) |
| Art. 17 | Quality management system |
| Arts. 18–19 | Providers keep documentation for 10 years and automatically generated logs for at least six months |
| Art. 25 | Responsibilities along the value chain; when a deployer or other party becomes a provider |
| Art. 26 | Deployer obligations: use per instructions, assign competent human oversight, monitor, keep logs for at least six months |
| Art. 27 | Fundamental rights impact assessment for certain deployers |
| Arts. 43, 49 | Conformity assessment and EU database registration |
| Art. 50 | Transparency: disclose AI interaction; machine-readable marking of synthetic content; disclose deepfakes |
| Art. 51 | GPAI models with systemic risk (presumed above 10²⁵ FLOPs of training compute) |
| Art. 53 | GPAI provider obligations: technical documentation, information for downstream providers, copyright policy, public summary of training content |
| Art. 55 | Additional obligations for systemic-risk GPAI: evaluations, adversarial testing, serious-incident reporting, cybersecurity |
| Arts. 72–73 | Post-market monitoring; serious-incident reporting within 15 days (2 days for widespread or critical-infrastructure incidents, 10 days for a death) |
| Art. 86 | Right to an explanation of individual decisions based on Annex III high-risk systems |
| Art. 99 | Fines up to €35M or 7% of worldwide turnover (prohibited practices), €15M or 3% (most other obligations), €7.5M or 1% (misleading information) |

Importers and distributors of high-risk systems are covered by Arts. 23 and 24. The previous README attributed these to Art. 28, which in the final text concerns notifying authorities.

### NIST AI Risk Management Framework 1.0 and Generative AI Profile

| Function | Relevance | Subcategories cited in AIGov |
|---|---|---|
| GOVERN | Policies, accountability, roles, third-party risk | 1.1 legal requirements, 1.6 AI inventory, 2.1 roles, 3.2 human-AI roles, 6.1 third-party policies, 6.2 third-party contingency |
| MAP | Context, intended purpose, impacts | 1.1 intended purpose and context, 3.5 human oversight, 4.1 legal and technology risks of components, 5.1 impact likelihood and magnitude |
| MEASURE | Testing, evaluation, monitoring | 2.4 production monitoring, 2.5 validity and reliability, 2.6 safety, 2.7 security and resilience, 2.8 transparency and accountability, 2.9 explainability, 2.10 privacy, 2.11 fairness and bias, 2.12 environmental impact, 2.13 TEVV effectiveness |
| MANAGE | Risk response and post-deployment | 2.4 supersede, disengage or deactivate, 3.1 third-party risk monitoring, 3.2 pre-trained model monitoring, 4.1 post-deployment monitoring (including appeal and override) |

NIST AI 600-1 (Generative AI Profile) adds generative-specific risks such as confabulation, information integrity, data privacy and intellectual property.

### GDPR (where personal data is processed)

- **Art. 5**: principles (lawfulness, purpose limitation, minimisation, accuracy, storage limitation, integrity, accountability)
- **Arts. 6 / 9**: lawful basis for personal data; conditions for special-category data
- **Arts. 13–15**: transparency and access, including meaningful information about automated decision logic (13(2)(f), 15(1)(h))
- **Art. 17**: right to erasure, which reaches vector stores, embeddings, features and training sets
- **Art. 21**: right to object (relevant when relying on legitimate interests for training)
- **Art. 22**: solely automated decisions with legal or similarly significant effects; safeguards of human intervention, expressing a view and contesting
- **Art. 25**: data protection by design and by default
- **Art. 28**: processor contracts
- **Art. 32**: security of processing, including pseudonymisation and encryption
- **Art. 35**: Data Protection Impact Assessment
- **Arts. 44–46**: international transfers
- **Art. 83**: fines up to €20M or 4% of worldwide turnover

### ISO/IEC 42001:2023

ISO/IEC 42001 specifies requirements for an AI Management System (AIMS). Annex A lists 38 reference controls, which organisations select through their Statement of Applicability.

**Core clauses**

| Clause | Topic |
|---|---|
| 4 | Context of the organisation: issues, interested parties, scope, and the AIMS (4.1–4.4) |
| 5.2 / 5.3 | AI policy; roles, responsibilities and authorities |
| 6.1.2 | AI risk assessment |
| 6.1.3 | AI risk treatment, including the Statement of Applicability |
| 6.1.4 | AI system impact assessment |
| 6.2 | AI objectives and planning to achieve them |
| 8.2–8.4 | Performing AI risk assessment, risk treatment and impact assessment in operation |
| 9 / 10 | Performance evaluation; improvement |

**Annex A controls cited in AIGov**

| Control | Title |
|---|---|
| A.3.2 | AI roles and responsibilities |
| A.4.3 | Data resources |
| A.4.5 | System and computing resources |
| A.4.6 | Human resources |
| A.5.2 | AI system impact assessment process |
| A.5.3 | Documentation of AI system impact assessments |
| A.5.4 | Assessing AI system impact on individuals or groups of individuals |
| A.5.5 | Assessing societal impacts of AI systems |
| A.6.2.2 | AI system requirements and specification |
| A.6.2.3 | Documentation of AI system design and development |
| A.6.2.4 | AI system verification and validation |
| A.6.2.5 | AI system deployment |
| A.6.2.6 | AI system operation and monitoring |
| A.6.2.7 | AI system technical documentation |
| A.6.2.8 | AI system recording of event logs |
| A.7.2 | Data for development and enhancement of AI system |
| A.7.3 | Acquisition of data |
| A.7.4 | Quality of data for AI systems |
| A.7.5 | Data provenance |
| A.7.6 | Data preparation |
| A.8.2 | System documentation and information for users |
| A.8.3 | External reporting |
| A.8.4 | Communication of incidents |
| A.8.5 | Information for interested parties |
| A.9.2 | Processes for responsible use of AI systems |
| A.9.4 | Intended use of the AI system |
| A.10.2 | Allocating responsibilities |
| A.10.3 | Suppliers |
| A.10.4 | Customers |

ISO/IEC 42001 has no dedicated controls for privacy, access control or fairness. Fairness, privacy, security, safety, and transparency and explainability are listed as potential objectives in Annex C. AIGov pairs ISO/IEC 42001 with ISO/IEC 27001 for security controls and points to ISO/IEC 27701 for privacy.

### ISO/IEC 27001:2022 (controls cited)

| Theme | Controls |
|---|---|
| Classification, labelling and transfer | A.5.12, A.5.13, A.5.14 |
| Access control | A.5.15, A.5.18, A.8.2, A.8.5 |
| Supplier and cloud security | A.5.19–A.5.23 |
| Configuration, deletion, masking, leakage prevention | A.8.9, A.8.10, A.8.11, A.8.12 |
| Redundancy, logging, monitoring, clock sync | A.8.14, A.8.15, A.8.16, A.8.17 |
| Network security and segregation | A.8.20, A.8.22 |
| Cryptography and change management | A.8.24, A.8.32 |

### OWASP Top 10 for LLM Applications (2025)

| ID | Risk |
|---|---|
| LLM01 | Prompt Injection |
| LLM02 | Sensitive Information Disclosure |
| LLM03 | Supply Chain |
| LLM04 | Data and Model Poisoning |
| LLM05 | Improper Output Handling |
| LLM06 | Excessive Agency |
| LLM07 | System Prompt Leakage |
| LLM08 | Vector and Embedding Weaknesses |
| LLM09 | Misinformation |
| LLM10 | Unbounded Consumption |

### Canada

| Instrument | Relevance |
|---|---|
| PIPEDA (Schedule 1 principles) | 4.1.3 accountability for transfers to third parties for processing, 4.3 consent, 4.4 limiting collection, 4.5 limiting use and retention (4.5.3 destruction), 4.7 safeguards |
| Québec Law 25 | s. 3.3 privacy impact assessment for systems projects; s. 12.1 notice of decisions based exclusively on automated processing, with disclosure of factors and the right to submit observations; s. 17 assessment before personal information leaves Québec; s. 23 anonymisation (with its 2024 regulation) |
| TBS Directive on Automated Decision-Making | Algorithmic Impact Assessment and impact-level controls for federal institutions |
| OSFI Guideline E-23 | Model risk management, including AI/ML models, for federally regulated financial institutions; effective 1 May 2027 |
| Bill C-36 (Protecting Privacy and Consumer Data Act) | Tabled 15 June 2026; would replace PIPEDA Part 1 and require disclosure of automated decision systems with legal or similarly significant effects. Not yet law at time of writing |
| AIDA (Bill C-27, Part 3) | Died on the Order Paper in January 2025; no federal AI-specific statute is in force |

---

## Corrections from the Previous Version

For anyone comparing exported reports or older diagrams, these citations changed:

| Previous citation | Problem | Now |
|---|---|---|
| ISO/IEC 42001 A.6.3, A.6.3.2, A.6.3.3, A.6.3.5, A.6.4.2–A.6.4.4, A.6.5.2, A.6.7.3, A.6.7.4, A.6.2.9, A.9.4.2 | These controls don't exist | A.7.2–A.7.6 (data), A.6.2.3–A.6.2.8 (life cycle), A.8.4 (incidents) |
| ISO/IEC 42001 A.6.2.5 "fairness", A.6.2.6 "explainability", A.6.2.7 "privacy by design", A.6.2.8 "security" | They are deployment, operation and monitoring, technical documentation, and event logs | Annex C objectives, plus ISO/IEC 27001 and 27701 for security and privacy |
| ISO/IEC 42001 A.7.2 "technical documentation", A.7.3 "record keeping" | They are data for development and acquisition of data | A.6.2.7 technical documentation; A.6.2.8 event logs |
| ISO/IEC 42001 A.9.3 "human oversight", A.9.4 "incident management" | They are objectives for responsible use and intended use | A.9.2 responsible use processes; A.8.4 communication of incidents |
| ISO/IEC 42001 A.10.4 "responsible procurement" | It is about customers | A.10.3 suppliers |
| ISO/IEC 42001 "Clause 3.2, 4.4, 5.3" as listed | Clause 3 is terms and definitions; 4.4 is the AIMS itself; 5.3 is roles | See Core clauses above |
| ISO/IEC 42001 "A.6" for third parties | Third-party controls are A.10 | A.10.2, A.10.3 |
| NIST GOVERN 1.7 for oversight | It is decommissioning | MAP 3.5, GOVERN 3.2 |
| NIST GOVERN 4 / GOVERN 5 for trust boundaries / vendors | They are risk culture and external engagement | MEASURE 2.7; GOVERN 6.1–6.2 |
| NIST GOVERN 6.1 for access control | It is third-party risk | MEASURE 2.7, with ISO/IEC 27001 controls |
| NIST MEASURE 2.5 for bias | It is validity and reliability | MEASURE 2.11 |
| NIST MANAGE 3.1 for drift | It is third-party risk monitoring | MEASURE 2.4, MANAGE 4.1 |
| EU AI Act Art. 28 for GPAI deployers / importers | Art. 28 concerns notifying authorities | Arts. 25, 26 (value chain, deployers); Arts. 23, 24 (importers, distributors) |
| EU AI Act Art. 55 for the 10²⁵ FLOPs threshold | The threshold is in Art. 51 | Art. 51 (classification); Art. 55 (obligations) |
| EU AI Act Art. 9 for conformity assessment | Conformity assessment is Art. 43 | Art. 43 |
| EU AI Act Art. 12 applied to GPAI inference logging | Art. 12 applies to high-risk systems | Art. 12 for high-risk; Art. 53 for GPAI documentation |
| EU AI Act Art. 53 "published transparency report" | Art. 53 requires a public summary of training content | Corrected wording |
| Log retention "typically 5+ years" | The Act sets a minimum of six months (Arts. 19, 26(6)); documentation is kept 10 years (Art. 18) | Corrected |

---

> **Disclaimer:** AIGov helps document and visualise AI system data flows. It does not validate, audit or certify compliance with any regulation or standard. Guidance and automated findings are prompts for review, not legal advice. Regulatory dates reflect the texts as of December 2026 and should be confirmed against official sources. All diagrams and governance assessments should be reviewed by qualified legal, privacy, security and AI risk practitioners as part of a formal governance programme.
