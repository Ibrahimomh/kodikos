# Target Document Specifications (The 7 High-Effort Modules)

The system focuses exclusively on **7 high-effort, mandatory GMP documents** (excluding short/trivial forms like 1-page release certificates or automated XML serialization logs). All 7 are universal GMP requirements enforced locally in Algeria by the ANPP and Executive Decree No. 22-247.

---

## Module 1: Batch Manufacturing Record (BMR / Dossier de lot)
* **Effort & Size:** 50–500+ pages; 1–5 days shop-floor entry + 2–6 hours QA reconciliation.
* **UI Inputs:** Product code, Batch number (Lot N°), Production & Packaging line IDs.
* **Data/Files Needed:** Master Batch Record (MBR) template, scanned shop-floor BMR PDFs (or MES logs), ERP material issue logs, equipment cleaning/calibration logs, label reconciliation sheets.
* **Processing Required:**
  * OCR + handwriting recognition for timestamps, weights, IPC values, and operator initials.
  * Rule-based ALCOA+ compliance engine (blank fields, date sequences, strike-throughs, calibration validity).
  * Mass-balance and label-yield calculator.
* **Generated Output:** Compiled, indexed BMR packet + **Exception Summary Report** (Review-by-Exception) flagging only anomalies, missing signatures, or out-of-range steps.

## Module 2: QC Laboratory Dossier & Certificate of Analysis (CoA)
* **Effort & Size:** 1–3 pages (CoA) + 20–80 pages (raw QC file); 1–5 days.
* **UI Inputs:** Batch number (Lot N°), material type (Raw Material vs. Finished Product), pharmacopeia standard (EP, USP, or internal AMM spec).
* **Data/Files Needed:** Approved Product Specification Sheet, raw instrument exports (HPLC/GC chromatograms, UV-Vis, Karl Fischer, dissolution CSV/PDFs), reference standard certificates, analyst qualification matrix.
* **Processing Required:**
  * Deterministic formula engine (assay potency, relative retention times, impurity percentages directly from raw peak areas).
  * Specification comparator auto-flagging Out-of-Specification (OOS) or Out-of-Trend (OOT) values.
* **Generated Output:** Standardized CoA + indexed Raw Analytical Dossier linking every result to its chromatogram and instrument ID.

## Module 3: Analytical Method Transfer Protocol & Report
* **Effort & Size:** 15–60 pages (+ raw chromatograms); 2–6 weeks (up to 12 weeks for full revalidation).
* **UI Inputs:** Product & test name, transfer type (Comparative Testing, Co-validation, Full Revalidation), Originating vs. Receiving lab names, acceptance criteria (e.g., $\le 2.0\%$ mean difference, RSD limits).
* **Data/Files Needed:** Originating Method Validation Report (ICH Q2), Standard Analytical Procedure (SOP), paired lab datasets (CSV/Excel from both labs), receiving lab instrument IQ/OQ/PQ records.
* **Processing Required:**
  * Statistical engine (mean, standard deviation, %RSD, two-sample t-test / TOST equivalence test).
  * Two-stage generator: Stage 1 drafts the Transfer Protocol; Stage 2 ingests paired lab data to generate the Final Transfer Report.
* **Generated Output:** ANPP-compliant Transfer Protocol and Final Statistical Transfer Report.

## Module 4: Deviation / OOS Investigation & CAPA Report
* **Effort & Size:** 5–40+ pages; 3–5 days (Phase I) to 15–45 days (Phase II).
* **UI Inputs:** Event category (Lab OOS, Manufacturing Deviation, Equipment Failure, Raw Material), affected batch number(s), discovery timestamp, brief 2–3 sentence incident summary.
* **Data/Files Needed:** BMR & LIMS records for affected batch, equipment maintenance/calibration logs, environmental monitoring data, historical Deviation/CAPA database (past 24 months), ERP batch genealogy.
* **Processing Required:**
  * Chronological timeline reconstructor (operator actions + machine logs + lab timestamps).
  * Semantic search across historical deviations to surface recurring root causes.
  * Impact-assessment logic listing all other batches sharing the same raw material lot or equipment.
* **Generated Output:** Structured Phase I / Phase II Investigation Report (5-Whys / Fishbone root cause draft, impacted batch list, proposed CAPA table with owners/due dates).

## Module 5: Written Quality Unit SOPs (Procédures Opératoires Standardisées)
* **Effort & Size:** 5–25 pages per SOP; 1–3 weeks.
* **UI Inputs:** SOP title, department (QA, QC, Production, Warehouse), trigger (New, Periodic Revision, Regulatory Update), role responsibility matrix.
* **Data/Files Needed:** Company SOP Master Template, previous SOP version (if revising), linked Change Control/CAPA, reference regulatory text (e.g., Decree 22-247, ANPP note) or equipment manual.
* **Processing Required:**
  * Grounded technical writer LLM restricted strictly to uploaded regulatory/equipment sources.
  * Cross-reference checker verifying cited form numbers and sub-SOPs exist and are active.
* **Generated Output:** Formatted SOP Draft + Redline / Change Summary Table + Operator Training Quiz Questions.

## Module 6: Annual Product Quality Review (APQR / RQP)
* **Effort & Size:** 50–250+ pages per product/year; 4–6 weeks per product.
* **UI Inputs:** Product name / AMM registration number, 12-month review period.
* **Data/Files Needed:** ERP Batch Master List (manufactured, rejected, reworked), LIMS Export (all assay, dissolution, impurity, stability results), QMS Export Logs (deviations, OOS, CAPAs, change controls, complaints, recalls, supplier audits), previous year's APQR.
* **Processing Required:**
  * Statistical Process Control (SPC) engine computing control charts, mean, standard deviation, and process capability indices ($C_{pk}$, $P_{pk}$).
  * Trend-detection rules flagging gradual assay drift or rising rejection rates.
* **Generated Output:** Complete APQR document with auto-generated statistical charts, summary tables, and executive conclusions on process stability/revalidation needs.

## Module 7: Post-Release Batch Recall & Withdrawal Dossier
* **Effort & Size:** 10–50+ pages; 24–72 hours (initial alert) + 2–4 weeks (closure).
* **UI Inputs:** Defective batch number(s), defect severity class (Class I, II, III), nature of defect, linked Deviation/Complaint ID.
* **Data/Files Needed:** ERP/WMS Distribution Logs (produced, quarantined, shipped by wholesaler, invoice, date, quantity), ANPP Official Notification Templates, (Stage 2) Wholesaler Return Notes & Destruction Certificates.
* **Processing Required:**
  * Instant batch-genealogy and shipment aggregator mapping 100% of distributed units.
  * Reconciliation calculator: $\text{Manufactured Qty} = \text{Warehouse Quarantine} + \text{Returned Qty} + \text{Unrecovered Qty}$ (% recovery rate).
* **Generated Output:** Stage 1 Emergency Notification Package (ANPP alert + distribution list) and Stage 2 Final Recall Closure Report (reconciliation ledger + root-cause summary).