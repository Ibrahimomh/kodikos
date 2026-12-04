# System Architecture & Core UX Principles

## 1. Dual-Mode Data Ingestion Architecture
Because pharmaceutical factories (especially in Algeria) operate at varying levels of digital maturity, **every module must support two ingestion modes**:
1. **API / Database Connectors:** Automated pulls from modern factory systems.
2. **File Drop / OCR Ingestion:** Drag-and-drop uploads for scanned handwritten PDFs, Word templates, and Excel/CSV exports.

| Source Layer | Typical Factory Systems | Extracted Data |
| :--- | :--- | :--- |
| **ERP Connector / CSV** | SAP, Sage, Odoo, MEGA PHARMA, Silwane | Material lot numbers, weighed quantities, batch genealogy, yields, distributor dispatch logs |
| **LIMS / Lab Export** | Lab software, HPLC/GC PDF printouts, Excel | Raw assay results, dissolution, impurities, microbial counts, specification limits |
| **Shop-Floor / BMR Scan** | MES / eBR or high-res PDF scans of paper | Operator timestamps, signatures, in-process controls (IPC), equipment IDs, handwritten notes |
| **QMS / Document Store** | eQMS or shared network folders (Word/PDF) | Master formulas, approved SOPs, past deviations, CAPAs, calibration & training logs |

---

## 2. Hybrid Intelligence Engine (Deterministic + Generative)
To guarantee pharmaceutical-grade accuracy, the backend strictly separates **mathematical/logical verification** from **narrative drafting**:

* **Deterministic Engines (Python/SQL/Rules — Zero AI Guesswork):**
  * All math: mass balances, label yield reconciliation, assay potency calculations, SPC charts ($C_{pk}$, $P_{pk}$), t-tests/TOST equivalence tests, and recall stock reconciliation.
  * All hard compliance checks: ALCOA+ blank-field detection, chronological timestamp validation, specification limit comparisons (OOS/OOT), and equipment calibration expiry checks.
* **AI / ML Engines (OCR, Vision, & Grounded LLMs):**
  * Document AI / Vision OCR for extracting handwritten shop-floor entries, signatures, and strike-throughs from scanned BMRs.
  * Semantic search / RAG for linking current deviations to historical CAPAs and SOPs.
  * Grounded LLM drafting for synthesizing structured narrative sections (SOP steps, investigation summaries, APQR executive conclusions) **strictly constrained to retrieved source data**.

---

## 3. Core UX Principle: Split-Screen Evidence Viewer
To build trust with licensed pharmacists and enable rapid verification before sign-off, **every document module must use a two-pane split-screen interface**:

* **Left Pane (Generated Draft / Report):**
  * Structured document sections, auto-populated tables, statistical charts, and highlighted exception flags (e.g., red for OOS/missing signature, amber for OOT/drift).
  * Editable by the pharmacist with full tracked-changes history.
* **Right Pane (Source Evidence Viewer):**
  * **Value-Level Traceability:** Every generated number, table cell, or factual claim in the Left Pane is a clickable citation.
  * Clicking a citation immediately opens and highlights the exact source line in the Right Pane (e.g., the specific row in the LIMS CSV, the ERP dispatch invoice, or the bounding box on page 142 of the scanned BMR PDF).
* **Sign-Off Gate:**
  * The export/finalize button remains locked until the pharmacist reviews all flagged exceptions and applies their authenticated electronic signature.