# RISK REGISTER – PHARMACY POS & INVENTORY SYSTEM

This Risk Register identifies potential project risks, assesses their impact and likelihood, and defines mitigation strategies to ensure successful project execution.

**Project Name:** Pharmacy POS System
**Version:** 1.0
**Date:** 2025-11-30
**Author:** John Deniel Dela Peña

---

## Risk Scoring Matrix

| Score | Likelihood × Impact | Action |
|:-----:|:-------------------|:-------|
| 9 | High × High | Immediate action required |
| 6 | High × Medium or Medium × High | Priority attention |
| 4 | Medium × Medium | Monitor closely |
| 3 | Low × High or High × Low | Plan contingency |
| 2 | Low × Medium or Medium × Low | Monitor |
| 1 | Low × Low | Accept |

**Scoring:** Low=1, Medium=2, High=3; Score = Likelihood × Impact

---

## Risk Register

| Risk ID | Risk Description | Phase | Likelihood | Impact | Score | Mitigation Strategy | Contingency Plan | Risk Owner |
|:-------:|:-----------------|:------|:----------:|:------:|:-----:|:-------------------|:-----------------|:-----------|
| R001 | Hardware compatibility issues (printers, scanners) | Planning / Deployment | Medium (2) | High (3) | **6** | Conduct early hardware testing; vendor pre-verification; specify ESC/POS and HID requirements | Maintain spare hardware; fall back to manual entry for 24h max | Developer / Hardware Supplier |
| R002 | System downtime during deployment | Deployment | Medium (2) | High (3) | **6** | Schedule off-hours deployment; phased rollout; pre-deployment checklist | Rollback to previous system within 2 hours; keep manual backup procedures | Project Manager / Developer |
| R003 | Data loss or corruption during migration | Development / Deployment | Low (1) | High (3) | **3** | Full backup before migration; data integrity validation; test with sample data | Restore from backup; manual data re-entry for last 24h transactions | Developer / QA |
| R004 | User adoption challenges (pharmacists & cashiers) | Deployment / Training | Medium (2) | Medium (2) | **4** | Comprehensive training; user manuals; hands-on practice sessions | Extended support period; assign dedicated trainer; simplify UI if needed | Project Manager / QA |
| R005 | Delays in project schedule | Planning / Development | Medium (2) | Medium (2) | **4** | Regular status meetings; Gantt chart tracking; early warning system | Descope non-critical features; extend timeline with approval; add resources | Project Manager |
| R006 | Budget overrun | Planning / Development | Low (1) | Medium (2) | **2** | Track expenses weekly; require approval for unplanned costs | Use contingency budget (10%); defer nice-to-have features | Project Manager / Pharmacy Owner |
| R007 | Integration issues with third-party hardware | Development / Deployment | Medium (2) | Medium (2) | **4** | Integration testing early; vendor communication; compatibility matrix | Use alternative hardware model; manual workaround procedures | Developer / Hardware Supplier |
| R008 | Security vulnerabilities / data breaches | Planning / Development | Low (1) | High (3) | **3** | Secure coding practices; Argon2 password hashing; input validation; security testing | Immediate patch deployment; incident response procedure; notify affected users | Developer / QA |
| R009 | Change in project scope mid-development | Planning / Development | Medium (2) | Medium (2) | **4** | Change Request process; impact assessment; stakeholder approval | Defer to Phase 2; adjust timeline/budget; document for future iteration | Project Manager / Pharmacy Owner |
| R010 | Incorrect data entry by staff | Deployment / Operations | Medium (2) | Medium (2) | **4** | Input validation; confirmation dialogs; clear error messages; training | Audit log review; data correction by admin; re-training | Developer / QA |
| R011 | Power outages causing data loss | Deployment / Operations | Medium (2) | High (3) | **6** | Session recovery (auto-save); UPS recommendation; regular backups | Restore from last backup; recover cart via session recovery dialog | Developer / Pharmacy Owner |

---

## Risk Summary by Priority

| Priority | Risks | Total Score |
|:---------|:------|:-----------:|
| **High (Score 6)** | R001, R002, R011 | 18 |
| **Medium (Score 4)** | R004, R005, R007, R009, R010 | 20 |
| **Low (Score 3)** | R003, R008 | 6 |
| **Minimal (Score 2)** | R006 | 2 |

---

_This Risk Register will be updated continuously throughout the project lifecycle to track new risks, monitor existing risks, and ensure mitigation strategies are implemented effectively._
