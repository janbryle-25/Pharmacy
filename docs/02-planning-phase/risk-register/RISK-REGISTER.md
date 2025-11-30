# RISK REGISTER – PHARMACY POS & INVENTORY SYSTEM

This Risk Register identifies potential project risks, assesses their impact and likelihood, and defines mitigation strategies to ensure successful project execution.

**Project Name:** Pharmacy POS System
**Version:** 1.0
**Date:** 2025-11-30
**Author:** John Deniel Dela Peña

---

| Risk ID | Risk Description                                                  | Phase                    | Likelihood | Impact | Mitigation / Contingency Plan                                                                                | Risk Owner                       |
| ------- | ----------------------------------------------------------------- | ------------------------ | ---------- | ------ | ------------------------------------------------------------------------------------------------------------ | -------------------------------- |
| R001    | Hardware compatibility issues (POS terminals, printers, scanners) | Planning / Deployment    | Medium     | High   | Conduct early hardware testing and vendor verification; maintain spare hardware for deployment.              | Developer / Hardware Supplier    |
| R002    | System downtime during deployment                                 | Deployment               | Medium     | High   | Schedule deployment during off-hours; perform phased rollout; have rollback procedures ready.                | Project Manager / Developer      |
| R003    | Data loss or corruption during migration                          | Development / Deployment | Low        | High   | Backup all existing data; validate data integrity before and after migration.                                | Developer / QA                   |
| R004    | User adoption challenges (pharmacists & cashiers)                 | Deployment / Training    | Medium     | Medium | Conduct comprehensive training sessions; prepare user manuals; provide post-deployment support.              | Project Manager / QA             |
| R005    | Delays in project schedule                                        | Planning / Development   | Medium     | Medium | Monitor tasks using Gantt Chart; hold regular status meetings; adjust resources if needed.                   | Project Manager                  |
| R006    | Budget overrun                                                    | Planning / Development   | Low        | Medium | Track expenses against budget regularly; approve additional costs only with Pharmacy Owner consent.          | Project Manager / Pharmacy Owner |
| R007    | Integration issues with third-party hardware or software          | Development / Deployment | Medium     | Medium | Perform integration testing early; maintain vendor communication; have contingency workflows.                | Developer / Hardware Supplier    |
| R008    | Security vulnerabilities / data breaches                          | Planning / Development   | Low        | High   | Implement secure coding practices; conduct security testing; limit access to sensitive data.                 | Developer / QA                   |
| R009    | Change in project scope mid-development                           | Planning / Development   | Medium     | Medium | Use Change Request / Change Log process; assess impact before approval; communicate changes to stakeholders. | Project Manager / Pharmacy Owner |
| R010    | Incorrect data entry by staff                                     | Deployment / Operations  | Medium     | Medium | Implement input validation, confirmation dialogs, and alerts; provide clear error messages; train staff on proper data entry procedures. | Developer / QA                   |
| R011    | Power outages causing data loss or system interruption            | Deployment / Operations  | Medium     | High   | Implement auto-save functionality; encourage use of UPS; ensure regular local backups; design graceful shutdown procedures. | Developer / Pharmacy Owner       |

---

_This Risk Register will be updated continuously throughout the project lifecycle to track new risks, monitor existing risks, and ensure mitigation strategies are implemented effectively._
