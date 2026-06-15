# 📋 Compliance-Control-Matrix

> **Multi-Framework Compliance Control Mapping & Gap Analysis**  
> A structured compliance project cross-referencing major security frameworks (PCI DSS, ISO 27001, NIST CSF, SOX ITGC, CIS Controls) with a mock gap analysis and Python-based reporting automation.

---

## 📌 Project Overview

Understanding how compliance frameworks relate to each other — and how to assess an organisation's posture against them — is a critical skill for any security analyst. This project demonstrates:

- **Control mapping** across 5 major frameworks in a single reference matrix
- **Gap analysis methodology** applied to a fictional organisation (ACME Corp)
- **Remediation roadmap** development with prioritised timelines
- **Python automation** to generate gap analysis reports from the control matrix

This was built to reflect real-world compliance assessment work, including the frameworks referenced in enterprise security roles: **PCI DSS, SOX, ISO 27001, NIST CSF, and GCC/ISAP**.

---

## 📂 Repository Structure

```
Compliance-Control-Matrix/
├── README.md                          ← You are here
├── compliance_glossary.md             ← Definitions of key terms & frameworks
│
├── control_matrix.xlsx               ← Master cross-reference (Excel)
├── control_matrix.csv                ← Machine-readable version
│
├── /gap_analyses
│   ├── mock_pci_dss_gap_analysis.md  ← Full mock PCI DSS assessment
│   ├── mock_iso27001_gap_analysis.md ← ISO 27001 Annex A assessment
│   └── gap_analysis_methodology.md  ← How to conduct a gap analysis
│
├── /framework_summaries
│   ├── PCI_DSS_v4_summary.md         ← PCI DSS v4.0 key requirements
│   ├── ISO27001_summary.md           ← ISO 27001:2022 Annex A controls
│   ├── NIST_CSF_summary.md           ← NIST CSF 2.0 functions & categories
│   ├── SOX_ITGC_summary.md           ← SOX IT General Controls overview
│   └── CIS_Controls_summary.md       ← CIS Controls v8 overview
│
└── gap_report_generator.py           ← Python: reads CSV → outputs report
```

---

## 🗂️ Control Matrix Overview

The master matrix (`control_matrix.csv`) maps **security controls** across all major frameworks in a single view. This answers the question: *"If we implement this one control, which compliance requirements does it satisfy?"*

### Frameworks Covered

| Framework | Version | Focus Area |
|-----------|---------|-----------|
| **NIST CSF** | 2.0 | Cybersecurity risk management |
| **ISO/IEC 27001** | 2022 | Information security management |
| **PCI DSS** | v4.0 | Payment card data protection |
| **SOX ITGC** | (COBIT-aligned) | Financial IT controls |
| **CIS Controls** | v8 | Prioritised security actions |

### Matrix Column Structure

```
Control_Domain | Control_Name | NIST_CSF_Ref | ISO_27001_Ref |
PCI_DSS_Req | SOX_ITGC | CIS_Control |
Implementation_Guidance | Evidence_Required | Priority
```

### Sample Rows

| Control | NIST CSF | ISO 27001 | PCI DSS | CIS |
|---------|---------|----------|---------|-----|
| Multi-Factor Authentication | PR.AC-7 | A.9.4.2 | Req 8.4 | CIS-6 |
| Audit Logging | DE.AE-3 | A.12.4.1 | Req 10.2 | CIS-8 |
| Vulnerability Scanning | ID.RA-1 | A.12.6.1 | Req 6.3 | CIS-7 |
| Encryption at Rest | PR.DS-1 | A.10.1.1 | Req 3.5 | CIS-3 |
| Incident Response Plan | RS.RP-1 | A.16.1.1 | Req 12.10 | CIS-17 |

---

## 🔍 Mock Gap Analysis — ACME Corp (PCI DSS v4.0)

A full gap analysis for a fictional SMB (200 employees, processes payment cards) is documented in `/gap_analyses/mock_pci_dss_gap_analysis.md`.

### Executive Summary

| Status | Count | % |
|--------|-------|---|
| Implemented | 22 | 55% |
| Partial | 11 | 28% |
| Not Implemented | 7 | 17% |
| **Total Controls Assessed** | **40** | — |

### Critical Gaps Identified (P1 — Immediate Action Required)

| Requirement | Gap | Risk | Effort |
|-------------|-----|------|--------|
| Req 10.2 — Audit Logs | No SIEM deployed | Critical | 40 hrs |
| Req 8.4 — MFA | No MFA on VPN | High | 16 hrs |
| Req 6.3 — Patch Management | No formal scan process | High | 24 hrs |

### Remediation Roadmap

**Phase 1 (0–30 days):** Address all Critical gaps — deploy SIEM, enforce MFA on VPN  
**Phase 2 (30–90 days):** Address High gaps — formalise patch management, data classification  
**Phase 3 (90–180 days):** Address Medium gaps — policy review, awareness training  

---

## ⚙️ Gap Report Generator

`gap_report_generator.py` reads the control matrix and an organisation assessment CSV, then produces a formatted gap report.

```bash
# Install dependency
pip install pandas

# Run the generator
python gap_report_generator.py \
  --matrix control_matrix.csv \
  --assessment org_assessment.csv \
  --output gap_report.txt

# Sample output:
# ============================================
#  COMPLIANCE GAP ANALYSIS REPORT
# ============================================
# Total Controls:     40
# Implemented:        22  (55.0%)
# Partial:            11  (27.5%)
# Not Implemented:     7  (17.5%)
#
# CRITICAL GAPS (Immediate Action Required):
# 1. Audit Logging (PCI Req 10.2) — No SIEM deployed
# 2. MFA Enforcement (PCI Req 8.4) — VPN lacks MFA
```

---

## 📚 Framework Quick Reference

### PCI DSS v4.0 — 12 Requirements Summary

| Req | Topic |
|-----|-------|
| 1–2 | Network security controls & secure configurations |
| 3–4 | Protect stored & transmitted cardholder data |
| 5–6 | Protect against malware & maintain secure systems |
| 7–8 | Restrict access & identify users |
| 9 | Restrict physical access |
| 10 | Log & monitor all access |
| 11 | Test security regularly |
| 12 | Maintain an information security policy |

### ISO 27001:2022 — Control Domains (Annex A)

Organisational (37) · People (8) · Physical (14) · Technological (34) = **93 controls total**

### NIST CSF 2.0 — Six Functions

`GOVERN → IDENTIFY → PROTECT → DETECT → RESPOND → RECOVER`

---

## 🎯 Skills Demonstrated

- ✅ Deep knowledge of PCI DSS v4.0, ISO 27001, NIST CSF, SOX, CIS Controls
- ✅ Cross-framework control mapping methodology
- ✅ Structured gap analysis and risk documentation
- ✅ Remediation roadmap development with effort estimation
- ✅ Python automation for compliance reporting
- ✅ Understanding of GCC / ISAP regulatory requirements

---

## 📖 References

- [PCI DSS v4.0 — PCI Security Standards Council](https://www.pcisecuritystandards.org/document_library)
- [NIST CSF 2.0](https://www.nist.gov/cyberframework)
- [ISO/IEC 27001:2022 Overview](https://www.iso.org/standard/27001)
- [CIS Controls v8](https://www.cisecurity.org/controls/v8)
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)

---

*Built as part of a cybersecurity portfolio, demonstrating compliance assessment skills aligned to roles requiring knowledge of PCI DSS, ISO 27001, SOX, NIST CSF, and GCC/ISAP frameworks.*
