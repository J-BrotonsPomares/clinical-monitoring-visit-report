# ONCO-2026-NSCLC-III: On-Site Clinical Monitoring Visit Report & CAPA Plan

**Reference Simulated Clinical Trial:** `ONCO-2026-NSCLC-III` (Phase III Intravenous Immunotherapy in Non-Small Cell Lung Cancer)  
**Author:** José Brotons Pomares — Biotechnology Undergraduate Student, Universidad Miguel Hernández de Elche (UMH)  
**Classification:** Independent Academic Project — Educational Simulation  
**Document Version:** `v1.0` (Executive Summary — September 20, 2026)

> **EDUCATIONAL SIMULATION AND TRANSPARENCY NOTICE:**  
> This repository contains an independent academic simulation developed entirely by José Brotons Pomares solely for educational and training purposes. The investigational compound (*Oncolumab*), clinical trial code (`ONCO-2026-NSCLC-III`), investigational site (*Hospital Central — Site 101*), patient record (*Subject 101-004*), and monitoring findings are fictitious. This project does **not** represent regulated activity before health authorities or actual work experience as a Clinical Research Associate (CRA) at a CRO, pharmaceutical company, or hospital.

---

## 1. Classification and Executive Summary

* **Functional Area:** Clinical Operations, On-Site Clinical Monitoring (CRA), Source Data Verification (SDV), Protocol Deviation Management, and CAPA Oversight.
* **Deliverable Type:** Executive On-Site Interim Monitoring Visit (IMV) Report and Corrective and Preventive Action (CAPA) Plan Summary.
* **Summary:** Simulated on-site monitoring report conducted on September 20, 2026, at Investigational Site 101 (*Hospital Central*) for the Phase III multicentre oncology trial `ONCO-2026-NSCLC-III` (intravenous Oncolumab immunotherapy in Non-Small Cell Lung Cancer). The report documents the detection of a critical source-to-eCRF transcription discrepancy during SDV that led to an unsafe drug administration, establishes its regulatory risk classification, and defines immediate containment and systemic CAPA controls aligned with **ICH-GCP E6(R3)** and **ALCOA+** data integrity standards.

---

## 2. Simulated Clinical and Monitoring Scenario (`ONCO-2026-NSCLC-III`)

| Study / Visit Parameter | Simulated Specification |
| :--- | :--- |
| **Protocol Code** | `ONCO-2026-NSCLC-III` |
| **Investigational Medicinal Product (IMP)** | Oncolumab (Intravenous Immunotherapy) |
| **Indication and Phase** | Non-Small Cell Lung Cancer (NSCLC) — Phase III |
| **Investigational Site** | Hospital Central (Site 101) |
| **Simulated Role and Visit Type** | Clinical Research Associate (CRA) — On-Site Interim Monitoring Visit (IMV) |
| **Monitoring Visit Date** | September 20, 2026 |
| **Critical Safety Threshold** | Protocol-mandated dosing prohibition when Absolute Neutrophil Count (ANC) is `< 1,000 cells/mm³` |

---

## 3. Key SDV Finding, ALCOA+ Data Integrity Breach, and Classification

During on-site **Source Data Verification (SDV)** of **Subject 101-004**, a critical discrepancy was identified between the original hospital laboratory source record and the Electronic Case Report Form (**eCRF**):

* **Source Record (`15/08/2026`, `09:00h`):** Original laboratory report documented an Absolute Neutrophil Count (ANC) of **`850 cells/mm³`** (Grade 3 neutropenia per NCI-CTCAE v5.0; `< 1,000 cells/mm³`).
* **eCRF Entry (`15/08/2026`):** Transcribed inaccurately into the EDC system as **`1,850 cells/mm³`**.
* **Clinical and Operational Consequence:** Relying on the erroneous transcription, site staff administered the intravenous Oncolumab infusion at **`11:30h`**—directly violating the protocol safety exclusion threshold (`ANC < 1,000 cells/mm³`) and exposing the participant to acute risk of neutropenic sepsis—and recorded the visit safety status as `"No AE"`.
* **Regulatory Classification:** **Critical Protocol Deviation (Critical Finding)** due to direct compromise of participant safety/rights and violation of **ALCOA+** data integrity principles (*Accurate, Complete, Consistent*).

---

## 4. Corrective and Preventive Action (CAPA) Plan

To contain immediate patient risk, restore eCRF data integrity, and prevent recurrence across site workflows, the following two-tier CAPA plan was established:

### 4.1. Corrective Actions (Immediate Containment)
1. **Urgent Clinical Assessment:** Immediate medical evaluation of Subject `101-004` by the Principal Investigator (PI) and close hematological follow-up.
2. **Non-Leading Data Query & eCRF Correction:** Issuance of a factual, non-leading **Data Query** in the EDC system instructing the site team to verify the original August 15, 2026 laboratory source report and update the eCRF ANC value accordingly (`850 cells/mm³`) with a full audit trail.
3. **Safety Module Reporting:** Formal recording of the Grade 3 neutropenia Adverse Event in the eCRF safety module (and expedited safety escalation/Medical Monitor review in accordance with protocol safety reporting timelines).

### 4.2. Preventive Actions (Systemic Process Controls)
1. **Pharmacy Dispensing Hard-Stop:** Implementation of a mandatory pre-infusion verification gate prohibiting Hospital Pharmacy from releasing or compounding Oncolumab without a current hematology lab sheet reviewed and signed by the Principal Investigator.
2. **Mandatory Site Retraining:** Documented retraining of all delegated site staff on **ICH-GCP E6(R3)** investigator responsibilities, protocol safety dosing criteria, and **ALCOA+** data integrity standards.
3. **CAPA Effectiveness Verification:** Scheduled effectiveness check during the next on-site **Interim Monitoring Visit (IMV)** at **30 days**, including 100% SDV of pre-infusion laboratory clearances and pharmacy release logs.

---

## 5. Repository Deliverables

| File | Description | Status |
| :--- | :--- | :---: |
| [`README.md`](./README.md) | Technical project summary, SDV finding overview, CAPA structure, regulatory references, and simulation notice. | Current (`v1.0`) |
| [`Project CLINICAL MONITORING VISIT REPORT (EN).pdf`](https://github.com/J-BrotonsPomares/clinical-monitoring-visit-report/blob/48649159c258dea559e1cb5f5fdc21a0b9ed8063/Project%20CLINICAL%20MONITORING%20VISIT%20REPORT%20(EN).pdf) | Executive Monitoring Visit Report & CAPA Plan Summary — **English Edition**. | Current (`v1.0`) |
| [`Proyecto CLINICAL MONITORING VISIT REPORT.pdf`](https://github.com/J-BrotonsPomares/clinical-monitoring-visit-report/blob/48649159c258dea559e1cb5f5fdc21a0b9ed8063/Proyecto%20CLINICAL%20MONITORING%20VISIT%20REPORT.pdf) | Executive Monitoring Visit Report & CAPA Plan Summary — **Spanish Edition**. | Current (`v1.0`) |

---

## 6. Demonstrated Technical Competencies

* **Source Data Verification (SDV) & ALCOA+ Integrity:** Cross-checking clinical source records against eCRF entries to detect critical transcription errors affecting subject eligibility and dosing safety.
* **Protocol Deviation Classification:** Evaluating clinical safety impact to distinguish critical protocol deviations from minor transcription discrepancies.
* **Neutral Query Management:** Structuring factual, non-leading eCRF queries that preserve investigator data ownership and full audit trail compliance.
* **Systemic CAPA Design:** Translating an isolated human transcription error into a physical/procedural barrier (PI-signed lab gate at Pharmacy) with defined 30-day effectiveness verification.

---

## 7. Reference Regulatory and Scientific Sources

1. **ICH Harmonised Guideline E6(R3):** *Guideline for Good Clinical Practice (GCP) — Principles and Annex 1* (Step 4, January 2025; EU effective date July 2025).
2. **European Union:** *Regulation (EU) No 536/2014 of the European Parliament and of the Council of 16 April 2014 on clinical trials on medicinal products for human use* (CTR).
3. **National Cancer Institute (NCI):** *Common Terminology Criteria for Adverse Events (CTCAE) Version 5.0* (Neutrophil count decreased grading criteria).

---

## 8. Limitations and Credibility Rule

* **Fictitious Nature:** Oncolumab, protocol `ONCO-2026-NSCLC-III`, Hospital Central (Site 101), and Subject `101-004` are hypothetical constructs created for applied clinical monitoring training.
* **Scope of Deliverable:** The attached PDF represents a concise 2-page executive summary of the monitoring finding and CAPA plan rather than a full multi-page CTMS Monitoring Visit Report or live EDC/safety database export.

---

## 9. Authorship and Portfolio

* **Author:** José Brotons Pomares — BSc in Biotechnology (in progress), Universidad Miguel Hernández de Elche (UMH)
* **Web Portfolio:** [j-brotonspomares.github.io](https://j-brotonspomares.github.io)
* **GitHub Profile:** [github.com/J-BrotonsPomares](https://github.com/J-BrotonsPomares)
* **LinkedIn:** [linkedin.com/in/j-brotonspomares](https://www.linkedin.com/in/j-brotonspomares)
