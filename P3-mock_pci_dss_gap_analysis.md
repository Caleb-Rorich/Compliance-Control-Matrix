# Mock Gap Analysis — ACME Corp vs PCI DSS v4.0

**Organisation:** ACME Corp (Fictional SMB)  
**Industry:** Retail — accepts payment cards online and in-store  
**Employees:** ~200  
**Assessor:** Caleb Rorich  
**Assessment Date:** 2024-01  
**Framework:** PCI DSS v4.0  
**Scope:** Cardholder Data Environment (CDE) — e-commerce platform, point-of-sale systems, payment processing server

---

## 1. Executive Summary

ACME Corp processes approximately 5,000 card transactions per month across online and in-store channels, placing them in **PCI DSS SAQ D (Merchant)** scope. This gap analysis assessed compliance against all 12 PCI DSS v4.0 requirements.

**Overall compliance posture: Partial (55%)**

| Status | Count | % |
|--------|-------|---|
| ✅ Implemented | 22 | 55% |
| ⚠️ Partial | 11 | 28% |
| ❌ Not Implemented | 7 | 17% |
| **Total** | **40** | — |

**Critical finding:** ACME Corp does not currently have a SIEM solution in place (Requirement 10.2), and MFA is not enforced on remote VPN access (Requirement 8.4). Both findings represent P1-Critical risks that must be remediated before a formal QSA assessment can be passed.

---

## 2. Assessment Scope

**In-scope systems:**
- E-commerce web server (DMZ)
- Payment processing application server (internal)
- PostgreSQL database (stores tokenised card data)
- POS terminals (3 in-store locations)
- Network infrastructure connecting the above
- Staff accounts with access to the above

**Out of scope (confirmed isolation):**
- HR systems
- Internal file shares (no CDE access)
- Development / test environment (isolated, no real card data)

---

## 3. Detailed Findings

### Requirement 1 — Install and Maintain Network Security Controls

| Sub-Requirement | Status | Evidence Reviewed | Gap / Finding |
|----------------|--------|------------------|---------------|
| 1.2 — Network security controls in place | ✅ Implemented | Firewall config reviewed. Cisco ASA firewall in place. | None |
| 1.3 — Restrict inbound/outbound traffic to CDE | ⚠️ Partial | Firewall rules reviewed. Inbound restricted. Outbound all-permit rule identified. | **GAP:** Outbound "permit any" rule on CDE segment. Must restrict outbound to required destinations only. |
| 1.3.2 — Restrict all CDE inbound from internet | ✅ Implemented | Only ports 443 (HTTPS) and 8443 exposed. SSH restricted to management IP. | None |

**Remediation for 1.3 Gap:**
- Replace outbound `permit any` with explicit permit rules for required destinations only
- Document all required outbound flows and get security sign-off
- Review quarterly for rule creep

---

### Requirement 2 — Apply Secure Configurations

| Sub-Requirement | Status | Evidence Reviewed | Gap / Finding |
|----------------|--------|------------------|---------------|
| 2.2 — System configuration standards | ⚠️ Partial | CIS Benchmark partially applied to servers. Not applied to POS terminals. | **GAP:** POS terminals have no hardening documentation. Default vendor settings may be in use. |
| 2.2.1 — One primary function per server | ✅ Implemented | Web server confirmed to serve only web traffic. DB server dedicated. | None |
| 2.3.1 — Wireless security (WPA3/WPA2-E) | ✅ Implemented | In-store Wi-Fi uses WPA2-Enterprise. Guest network isolated. | None |

---

### Requirement 3 — Protect Stored Account Data

| Sub-Requirement | Status | Evidence Reviewed | Gap / Finding |
|----------------|--------|------------------|---------------|
| 3.3 — No full PAN stored post-authorisation | ✅ Implemented | Database stores only last 4 digits + token. Full PAN not retained. | None |
| 3.5 — PAN masking in display | ✅ Implemented | Application code reviewed — PAN masked as xxxxxxxx1234 in all outputs. | None |
| 3.5.1 — PAN rendered unreadable in storage | ✅ Implemented | Database column using AES-256 encryption. Encryption key stored separately. | None |

---

### Requirement 5 — Protect All Systems Against Malware

| Sub-Requirement | Status | Evidence Reviewed | Gap / Finding |
|----------------|--------|------------------|---------------|
| 5.2 — Anti-malware deployed | ⚠️ Partial | Windows servers covered by Windows Defender. Ubuntu servers have no anti-malware. POS terminals have vendor AV. | **GAP:** Ubuntu application servers lack anti-malware solution. |
| 5.3 — Anti-malware updated and active | ✅ Implemented | Defender auto-update confirmed. POS AV update logs reviewed (daily). | None |

---

### Requirement 8 — Identify Users and Authenticate Access

| Sub-Requirement | Status | Evidence Reviewed | Gap / Finding |
|----------------|--------|------------------|---------------|
| 8.2 — Unique IDs for all users | ✅ Implemented | AD account audit reviewed. No shared accounts found. | None |
| 8.3 — Password policy configured | ⚠️ Partial | GPO reviewed. 8-character minimum, complexity enforced. No MFA on application. | **GAP:** Password minimum is 8 characters — PCI DSS v4.0 now requires 12+ characters. |
| 8.4.2 — MFA for all access to CDE | ❌ Not Implemented | VPN configuration reviewed. No MFA on VPN — password only. RDP to servers also password-only. | **CRITICAL GAP:** MFA must be enforced for all remote access to the CDE. This is a P1-Critical finding. |
| 8.6 — Service accounts managed | ⚠️ Partial | 3 service accounts found. 2 have documented owners. 1 is orphaned (previous developer). | **GAP:** Orphaned service account must be reviewed and disabled or formally assigned. |

---

### Requirement 10 — Log and Monitor All Access

| Sub-Requirement | Status | Evidence Reviewed | Gap / Finding |
|----------------|--------|------------------|---------------|
| 10.2 — Audit log events captured | ❌ Not Implemented | No SIEM deployed. Logs exist on individual servers but not centralised. | **CRITICAL GAP:** Logs not centralised — cannot detect attacks spanning multiple systems. No real-time alerting. |
| 10.3 — Protect audit logs | ❌ Not Implemented | Local log files accessible to admin accounts. Logs could be tampered with. | **GAP:** Logs must be sent to a separate, log-only system where they cannot be modified. |
| 10.5 — Retain logs 12 months | ❌ Not Implemented | No formal log retention policy. Local logs may rotate after 30 days. | **GAP:** Must retain 12 months with 3 months immediately accessible (PCI DSS 10.7). |
| 10.6 — Synchronise time (NTP) | ✅ Implemented | All servers confirmed syncing to internal NTP server → upstream stratum 2. | None |
| 10.7 — Failures of security controls detected | ❌ Not Implemented | No alerting when AV goes offline, firewall drops, or logging fails. | **GAP:** Must detect and respond to failures of critical security controls. |

---

### Requirement 11 — Test Security

| Sub-Requirement | Status | Evidence Reviewed | Gap / Finding |
|----------------|--------|------------------|---------------|
| 11.3 — External penetration test | ⚠️ Partial | Last pen test was 18 months ago. PCI DSS requires annually minimum. | **GAP:** Overdue for annual penetration test. |
| 11.3 — Internal pen test | ❌ Not Implemented | No internal penetration test has been conducted. | **GAP:** Internal pen test required as well as external. |
| 11.4 — Intrusion detection | ⚠️ Partial | Firewall IDS signatures enabled. No dedicated IDS/IPS or network monitoring. | **GAP:** Perimeter IDS only — no internal east-west traffic monitoring. |

---

## 4. Prioritised Remediation Roadmap

### Phase 1 — Immediate (0–30 days) | P1-Critical

| Finding | Action | Effort | Owner |
|---------|--------|--------|-------|
| No MFA on VPN/Remote Access (Req 8.4) | Deploy MFA (Duo, Okta, or Azure MFA) for VPN and RDP. Disable access for non-compliant users after 30-day grace period. | 16 hrs | IT Security |
| No SIEM / centralised logging (Req 10.2) | Deploy Wazuh (open source) or subscribe to cloud SIEM. Configure all in-scope systems as log sources. | 40 hrs | IT Security + SysAdmin |
| Logs not protected from tampering (Req 10.3) | Configure SIEM to be log-only destination. Remove log write access from admin accounts on source systems. | 8 hrs | SysAdmin |
| No log retention policy (Req 10.7) | Configure log rotation to retain 12 months. Implement cold storage for months 4–12. | 8 hrs | SysAdmin |

### Phase 2 — Short Term (30–90 days) | P2-High

| Finding | Action | Effort | Owner |
|---------|--------|--------|-------|
| Password minimum 8 chars (Req 8.3) | Update GPO: minimum 12 characters. Force password reset cycle within 90 days. | 4 hrs + user comms | IT Admin |
| Outbound firewall permit-any (Req 1.3) | Document required outbound flows. Replace permit-any with explicit rules. Test and verify. | 24 hrs | Network Team |
| No anti-malware on Linux servers (Req 5.2) | Deploy ClamAV + Wazuh malware detection on Ubuntu application servers. | 8 hrs | SysAdmin |
| Orphaned service account (Req 8.6) | Review and disable. If still needed, formally assign owner and rotate password. | 2 hrs | IT Admin |

### Phase 3 — Medium Term (90–180 days) | P3-Medium

| Finding | Action | Effort |
|---------|--------|--------|
| Overdue penetration test (Req 11.3) | Engage QSA-approved pen tester for external and internal test. Budget: $5,000–$15,000. | Project |
| POS hardening gap (Req 2.2) | Apply CIS Benchmark for POS OS. Document baseline. | 20 hrs |
| No internal IDS (Req 11.4) | Deploy Wazuh HIDS on all in-scope servers. Configure network flow monitoring. | 24 hrs |
| Security control failure alerting (Req 10.7) | Configure SIEM alerts for: AV offline, firewall rule change, logging failure, unexpected service stop. | 8 hrs |

---

## 5. Compliance Score by Requirement

| Requirement | Compliance % | Notes |
|-------------|-------------|-------|
| Req 1 — Network Controls | 75% | Outbound rule gap |
| Req 2 — Secure Configuration | 65% | POS hardening gap |
| Req 3 — Stored Data Protection | 100% | ✅ Fully compliant |
| Req 4 — Data in Transit | 100% | ✅ Fully compliant |
| Req 5 — Malware Protection | 70% | Linux server gap |
| Req 6 — Secure Systems | 80% | Patch process documented |
| Req 7 — Access Restriction | 85% | Good least privilege |
| Req 8 — Authentication | 55% | MFA critical gap |
| Req 9 — Physical Security | 90% | Good physical controls |
| Req 10 — Logging/Monitoring | 25% | SIEM critical gap |
| Req 11 — Testing | 45% | Pen test overdue, no IDS |
| Req 12 — Policy | 80% | Policies exist, some outdated |

**Overall: 55% compliant — Not ready for QSA audit. P1 gaps must be resolved first.**

---

## 6. Assessor Notes

This assessment was conducted as a portfolio exercise using a fictional organisation. Methodology followed PCI DSS v4.0 and the PCI DSS Self-Assessment Questionnaire D (SAQ D) for merchants. All findings and recommendations reflect real-world PCI DSS compliance requirements.

*A real PCI DSS assessment must be conducted by a Qualified Security Assessor (QSA) or by a trained internal assessor using the official ROC/SAQ process.*
