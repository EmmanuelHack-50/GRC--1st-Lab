# Lab 6 — Third-Party Risk Monitoring & Remediation Tracking

**Focus:** Ongoing third-party risk monitoring, remediation follow-up, reassessment triggers and residual risk  
**Environment:** Fictional EU-based digital services organisation  
**Framework lens:** ISO/IEC 27001:2022, ISO/IEC 27005:2022 and NIST CSF 2.0 (especially GV.SC)  
**Lab type:** Practical Cybersecurity GRC portfolio simulation

> **Portfolio disclaimer:** All organisations, vendors, dates, actions, evidence references and results in this lab are fictional. This is a self-directed learning exercise, not a real vendor review, external audit or compliance assessment.

## 1. How this lab builds on the previous work

This lab continues the third-party risk work introduced in **Lab 4 — Third-Party Vendor Risk Assessment**. Lab 4 used a questionnaire and scoring model to identify vendor control weaknesses and recommend treatment actions. Lab 5 then explored the quality of risk assessments and the importance of traceable evidence, clear ownership and defensible residual-risk decisions.

Lab 6 takes the next practical step: it follows selected vendor actions after the initial assessment, checks whether remediation is on track, identifies overdue items, considers events that should trigger reassessment and records the risk that remains.

The focus is not to repeat the original assessment. It is to show how a GRC analyst can maintain oversight after risks and treatment actions have been documented.

## 2. Business scenario

Northstar Digital Services (NDS), a fictional EU-based digital services company, relies on three external providers:

- **BalticPay UAB (Lithuania):** payment processing.
- **RhineCloud GmbH (Germany):** cloud hosting.
- **IberiaLogistics SL (Spain):** logistics SaaS.

These are the same fictional vendors used in Lab 4. Following the initial assessment, the organisation agreed remediation and evidence requests. The GRC analyst is now preparing a monitoring update as at **7 December 2026**.

The analyst's role is to maintain the action record, request updates, check evidence status, flag overdue actions and recommend escalation or reassessment where appropriate. The analyst does not independently accept risk on behalf of the business.

## 3. Objectives

By completing this exercise, I demonstrate how to:

- Maintain a simple third-party remediation tracker.
- Monitor agreed actions, owners, due dates and status.
- Identify and escalate overdue remediation.
- Distinguish vendor-reported completion from validated closure.
- Identify event-driven reassessment triggers.
- Record provisional residual risk and explain the rationale.
- Prepare a concise update for a GRC manager or risk owner.

## 4. Monitoring snapshot

The following is a fictional follow-up snapshot. The dates and status updates are scenario assumptions created for this exercise.

| Vendor | Previous assessment concern | Monitoring position at 7 Dec 2026 | GRC follow-up |
|---|---|---|---|
| BalticPay UAB | Validate assurance scope, incident-notification SLA, recovery and exit evidence | Evidence pack received; review not yet completed | Validate scope and completeness before recommending closure |
| RhineCloud GmbH | Vulnerability remediation tracking and recovery testing for critical workloads | Remediation update received; recovery evidence still outstanding; agreed due date is 12 Dec 2026 | Keep action open and follow up before the deadline |
| IberiaLogistics SL | Remote/privileged MFA, vulnerability SLAs, recovery testing and incident/subcontractor oversight | MFA evidence remains outstanding after the agreed 30 Nov 2026 date | Mark overdue, contact vendor and escalate to service/risk owner |

A vendor update is not the same as independent evidence validation. An action should only be closed when the required evidence has been reviewed and the relevant owner or reviewer has recorded the outcome.

## 5. Monitoring workflow

1. **Review the previous assessment:** carry forward the risk, agreed treatment, action owner and target date from Lab 4.
2. **Request an update:** ask the vendor or internal service owner for progress and supporting evidence.
3. **Update the tracker:** record the date, status, next step and evidence reference.
4. **Check overdue actions:** compare the agreed due date with the monitoring date. Record the reason for delay and escalate according to the organisation's process.
5. **Validate closure evidence:** check that the evidence is relevant, current, in scope and sufficient to support the claimed remediation.
6. **Consider reassessment:** review whether an incident, service change, new subcontractor or repeated missed deadline changes the risk picture.
7. **Revisit residual risk:** update the rating only when there is a documented basis. The risk owner remains accountable for acceptance or further treatment.
8. **Report clearly:** summarise progress, overdue items, decisions required and next review dates.

## 6. Status definitions

| Status | Meaning |
|---|---|
| Not started | No meaningful remediation progress has been recorded |
| In progress | Work is underway and the agreed due date has not passed |
| Overdue | The agreed due date has passed and the action remains open |
| Evidence received — validation pending | The vendor supplied evidence, but it has not yet been reviewed and accepted |
| Closed — validated | Evidence was reviewed, found sufficient for the stated action and closure was recorded |
| Risk accepted | An authorised risk owner formally accepted the remaining risk, with rationale and review date |

Do not use **Closed — validated** simply because a vendor says that work is complete.

## 7. Reassessment triggers

A new or refreshed assessment may be needed when:

- A vendor experiences a material security incident or data breach.
- A critical service, hosting location or technical architecture changes.
- The vendor introduces a new subcontractor or fourth party with access to NDS data or systems.
- The service scope, data sensitivity or level of access increases.
- The vendor repeatedly misses agreed remediation deadlines.
- New information materially changes the original risk assumptions.
- A scheduled review or contract renewal is due.

The analyst should record the trigger, assess its relevance and refer the decision to the appropriate risk owner or GRC lead.

## 8. Residual risk approach

Residual risk is the exposure remaining after existing controls and completed treatment actions are considered. For this exercise, the monitoring record uses provisional ratings.

A rating should not be reduced solely because an action is reported as complete. The analyst should first review evidence, confirm scope and operating effectiveness where appropriate, and document limitations. If evidence is incomplete, retain the existing rating or record the uncertainty for risk-owner review.

## 9. Deliverables

- `01-third-party-monitoring-tracker.csv` — vendor status, key actions, due dates and next steps.
- `02-remediation-action-log.csv` — action-level ownership, status, evidence and escalation record.
- `03-reassessment-triggers.md` — event-driven reassessment guide and response examples.
- `04-residual-risk-and-monitoring-report.md` — provisional residual-risk rationale and management update.
- `05-linkedin-post.md` — LinkedIn post draft.

## 10. Key GRC observations

- Monitoring continues after the initial vendor assessment.
- Overdue remediation should be visible, assigned and escalated—not left in email follow-ups alone.
- Evidence received is not automatically evidence validated.
- Reassessment should be triggered by meaningful changes and events, not only by the annual calendar.
- Residual risk and risk acceptance require clear rationale and accountable ownership.

## 11. References

- ISO/IEC 27001:2022 — Information security management systems — Requirements.
- ISO/IEC 27005:2022 — Guidance on managing information security risks.
- NIST Cybersecurity Framework 2.0 — particularly Govern (GV.SC: Cybersecurity Supply Chain Risk Management).

These references provide a high-level framework lens. This exercise does not claim certification, formal compliance or assessment of any real vendor.
