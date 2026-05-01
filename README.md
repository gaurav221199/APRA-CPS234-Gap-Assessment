# APRA CPS 234 — Information Security Compliance Gap Assessment

> **Simulated GRC Engagement | Portfolio Project**
> Conducted as a structured portfolio exercise modelled on real-world APRA compliance practice.

---

## Project Overview

This project simulates an independent compliance gap assessment conducted for **SunState Super Fund** — a fictional $8B Australian superannuation fund facing an anticipated APRA supervisory review within 6 months.

The fund had never formally assessed its posture against **APRA Prudential Standard CPS 234 (Information Security)**. My role as a GRC Analyst was to assess all 29 controls across 6 CPS 234 domains, identify gaps, prioritise remediation, and deliver Board-ready reporting.

---

## The Scenario

| Detail | Info |
|---|---|
| **Client** | SunState Super Fund (simulated) |
| **Industry** | Superannuation — APRA-regulated |
| **Funds Under Management** | $8 billion |
| **Members** | 120,000 |
| **Trigger** | APRA supervisory letter — formal IS review in 6 months |
| **Analyst Role** | Independent GRC Analyst |
| **Engagement Ref** | CPS234-SUNSTATE-2024-001 |

---

## What I Did — Methodology

### Step 1 — Read the Standard
Downloaded and analysed APRA CPS 234 and CPG 234. Mapped each paragraph to a testable control statement. This is the benchmark everything was measured against.

### Step 2 — Evidence Request
Issued a formal **25-item Evidence Request List** to SunState covering all 6 CPS 234 domains. Each item was mapped to a specific CPS 234 paragraph reference.

### Step 3 — Evidence Review
Reviewed 20 documents and conducted stakeholder interviews with the IT Manager and Risk & Compliance Officer. Logged what each document showed and what gap it revealed in the **Evidence Log**.

### Step 4 — Control Assessment
Rated each of **29 controls** as Compliant, Partial, or Non-Compliant based on evidence collected. Wrote a justification and evidence note for every single rating.

### Step 5 — Gap Analysis
Identified 11 non-compliant and 14 partial controls. Grouped by section, assessed regulatory exposure, and prioritised by risk.

### Step 6 — Reporting
Produced the Excel gap assessment tool, Board-ready executive summary (Word), portfolio case study (PDF), and a 30/90/180-day remediation roadmap.

---

## Assessment Results

| Metric | Result |
|---|---|
| Total Controls Assessed | 29 |
| Compliant | 0 |
| Partial | 14 |
| Non-Compliant | 11 |
| Overall Score | 0% |
| RAG Status | 🔴 HIGH RISK |

---

## Section-by-Section Breakdown

| CPS 234 Domain | Total | Compliant | Partial | Non-Compliant | RAG |
|---|---|---|---|---|---|
| 1. Roles & Responsibilities | 5 | 0 | 4 | 1 | 🔴 High |
| 2. IS Capability | 6 | 0 | 3 | 2 | 🔴 High |
| 3. Policy Framework | 6 | 0 | 3 | 2 | 🔴 High |
| 4. Incident Management & Notification | 5 | 0 | 2 | 3 | 🔴 High |
| 5. IS Control Testing | 4 | 0 | 2 | 2 | 🔴 High |
| 6. APRA Notification | 3 | 0 | 0 | 3 | 🔴 High |

---

## Three Critical Findings

### 🔴 CF-01 — No APRA 72-Hour Notification Procedure `CPS 234 §32, §38`
No documented procedure exists for notifying APRA of a material IS incident within the required 72-hour window. The Risk & Compliance Officer was entirely unaware this obligation existed.

**Recommended Action:** Document and test a 72-hour notification procedure. Define who determines materiality (CEO + Board Chair). Train all IS-responsible staff.

**Target:** 30 days

---

### 🔴 CF-02 — Incident Response Plan Never Tested `CPS 234 §30`
The IRP was last updated in 2020 and has never been tested through a tabletop exercise, drill, or any other mechanism. CPS 234 §30 explicitly requires annual testing.

**Recommended Action:** Conduct a ransomware tabletop exercise within 60 days. Involve IT, Risk, Compliance, and a Board representative. Document findings and update the IRP.

**Target:** 60 days

---

### 🔴 CF-03 — Annual IS Self-Assessment Never Submitted to APRA `CPS 234 §39`
SunState has never submitted the required annual IS self-assessment to APRA. APRA maintains submission records — non-submission would be immediately apparent in any supervisory review.

**Recommended Action:** Complete and submit the APRA IS self-assessment with Board sign-off via the APRA Connect portal. Establish an annual calendar entry.

**Target:** 30 days

---

## Remediation Roadmap

### 🔴 30-Day Priority Actions
- Document and communicate APRA 72-hour notification procedure
- Submit overdue APRA annual IS self-assessment
- Obtain Board approval of updated IS Policy
- Conduct emergency IS awareness briefing for IS-responsible staff
- Formally designate IS responsible individual in writing
- Add IS incident notification clauses to top 3 vendor contracts

### 🟡 90-Day Actions
- Conduct ransomware tabletop exercise — document findings
- Complete information asset register with criticality classification
- Develop Data Classification Policy
- Develop Third-Party IS Policy
- Implement formal IS incident register (replace email thread)
- Re-engage external penetration testing firm
- Add IS test results to quarterly Risk Committee reporting pack

### 🟢 180-Day Actions
- Implement annual IS control testing program with formal schedule
- Develop Cloud Security Policy and BYOD Policy
- Establish annual policy review calendar with assigned owners
- Evaluate and implement enhanced detection capability (SIEM or MDR)
- IS awareness training — target 95%+ completion rate
- Conduct formal annual threat assessment — document and report
- Update all vendor contracts with IS security schedule
- Conduct second tabletop exercise to validate IRP improvements
- Submit updated APRA IS self-assessment with Board sign-off

---

## Deliverables

| Deliverable | Description |
|---|---|
| `tool/APRA_CPS234_Gap_Assessment_Tool.xlsx` | 6-sheet Excel workbook with Evidence Request List, Evidence Log, 29-control Assessment, Gap Report, Dashboard, and Legend |
| `evidence-templates/Evidence_Request_List.md` | Formal 25-item evidence request template mapped to CPS 234 paragraphs |
| `evidence-templates/Evidence_Log_Template.md` | Template for documenting what each document showed and what gap it revealed |
| `reports/Executive_Summary.docx` | Board-ready 1-page executive summary with KPI summary, findings table, and roadmap |
| `reports/Portfolio_Case_Study.pdf` | Full project case study for portfolio and job applications |
| `docs/Assessment_Methodology.md` | Detailed methodology documentation |
| `docs/CPS234_Control_Mapping.md` | Control-by-control mapping of CPS 234 requirements |

---

## Skills Demonstrated

| Category | Skills Applied |
|---|---|
| **Regulatory** | APRA CPS 234, CPG 234 interpretation and control mapping |
| **Risk** | ISO 31000 risk methodology, likelihood/impact assessment |
| **GRC** | Control gap analysis, evidence-based assessment, audit documentation |
| **Reporting** | Board-level executive reporting, RAG status reporting |
| **Tools** | Excel (Power Query, conditional formatting, formula-driven dashboards) |
| **Domains** | Third-party risk, incident management, IS policy framework, control testing |

---

## Frameworks Referenced

- **APRA CPS 234** — Information Security (primary standard)
- **APRA CPG 234** — Information Security (practice guide)
- **ISO 31000** — Risk Management
- **NIST CSF** — Cybersecurity Framework (for contextual benchmarking)
- **MITRE ATT&CK** — Referenced for threat scenario design (tabletop exercise)

---

## Repository Structure

```
APRA-CPS234-Gap-Assessment/
│
├── README.md                          ← You are here
│
├── tool/
│   └── APRA_CPS234_Gap_Assessment_Tool.xlsx   ← Main assessment workbook
│
├── evidence-templates/
│   ├── Evidence_Request_List.md       ← Template: what to request from client
│   └── Evidence_Log_Template.md       ← Template: what evidence revealed
│
├── reports/
│   ├── Executive_Summary.docx         ← Board-ready report
│   └── Portfolio_Case_Study.pdf       ← Full case study
│
└── docs/
    ├── Assessment_Methodology.md      ← How the assessment was conducted
    └── CPS234_Control_Mapping.md      ← Control-by-control reference
```

---

## Disclaimer

> This is a simulated portfolio project. SunState Super Fund is a fictional entity created for demonstration purposes. All findings, data, documents, and assessments are illustrative only and do not represent any real organisation. This project does not constitute legal or regulatory advice.

---

## About

**Gaurav Govind** — GRC Analyst | ISO 27001 Lead Auditor
📧 gauravwork2211@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/your-profile)
📍 Sydney, NSW
