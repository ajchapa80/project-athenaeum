# Project Athenaeum
## Building Cybersecurity Skills Into a Working Security Platform

**Master Index version: v3.0**

Project Athenaeum started as a place to document hands-on cybersecurity and IT labs. It is now complete and published through **Lab 29 — Technician Portal MVP**.

It grew into something much more interesting: a historical proof-of-work record of the learning, validation, and engineering journey that led into Business Guardian.

What began with VirtualBox, Linux, Windows administration, networking, and basic security testing has progressed into endpoint monitoring, Wazuh alert collection, Python-based security tooling, structured alert records, traceability, deterministic cybersecurity triage, and policy-controlled authorization.

The project now follows a clear technical progression:

```text
Build the Environment
        ↓
Monitor the Endpoint
        ↓
Generate Security Events
        ↓
Collect and Normalize Alerts
        ↓
Validate the Data
        ↓
Preserve Identity and Traceability
        ↓
Triage the Condition
        ↓
Evaluate Policy
        ↓
Require Approval When Necessary
        ↓
Determine Whether Action Is Allowed
```

Every major step was built, tested, documented, and preserved before the next layer was added.

**Nothing gets built twice.**

---

## What This Project Demonstrates

Project Athenaeum is my hands-on cybersecurity and information technology portfolio.

The goal is not simply to complete labs. The goal is to demonstrate how I approach technical problems:

- Build controlled environments
- Understand what the systems are actually doing
- Troubleshoot failures
- Work with real and controlled security data
- Write tools to process that data
- Define expected behavior before trusting the result
- Test normal and failure conditions
- Preserve evidence and traceability
- Separate technical severity from security conclusions
- Separate recommendations from authorization
- Fail safely when evidence or authorization is missing
- Document what worked, what failed, and what changed
- Extend validated work instead of constantly starting over

The repository includes working scripts, sanitized security data, screenshots, validation evidence, design documentation, technical writeups, and the history of the project as it has become more advanced.

Only sanitized, portfolio-appropriate material is published here.

---

## Focus Areas Demonstrated

The completed project sits at the intersection of security operations, software development, and practical defensive cybersecurity.

Current areas include:

- Security operations and alert investigation
- SIEM and endpoint telemetry
- Wazuh monitoring
- Windows and Linux administration
- Networking and vulnerability assessment
- Python security automation
- Vendor-neutral security-data processing
- Missing and malformed-data handling
- Multiple-alert processing
- Structured alert records
- Source-to-record traceability
- Deterministic cybersecurity triage
- Evidence-quality-first decision logic
- Investigation and policy-evaluation routing
- End-to-end detection and investigation validation
- Live read-only evidence integration
- Policy and authorization controls
- Human approval workflows
- Fail-closed security behavior
- Audit-oriented decision records
- Testing, repeatability, and failure isolation
- Human-controlled consequential security decisions
- Operator-facing security workflow design
- Progressive disclosure and independent-verification UX
- Vendor-neutral connector, observer, adapter, and independent-verifier architecture
- Separate customer-safe and technician-safe AI advisory experiences
- Customer-facing Initial Security Assessment composition
- Production-oriented, read-only Microsoft 365 / Entra integration foundations

---

## Selected Engineering Milestones

**Documented milestone cutoff: October 25, 2026**

These accomplishments come from separate stages of development. They do not imply that every capability was tested together in the installed release.

- **End-to-end security evidence:** Validated two repeatable Windows → Wazuh → Business Guardian investigation runs that preserved source traceability and stopped at human review without remediation. [Lab 18](lab-18-controlled-adversary-simulation-end-to-end-detection-validation/README.md)
- **A real, controlled firewall change:** Disabled one exact pre-existing Windows Firewall allow rule on an authorized isolated test workstation, independently verified the Disabled state, then separately approved and independently verified its restoration to Enabled. Exactly one forward dispatch and one rollback dispatch occurred, with no automatic closure or retry. [Lab 26](lab-26-first-dashboard-controlled-defensive-action/README.md) The earlier [Lab 22](lab-22-first-controlled-live-defensive-action-independent-verification/README.md) first-live-action milestone used manual teardown, not product rollback.
- **Customer and technician workspaces:** Built integrated interfaces with server-enforced organization boundaries, investigation workflows, structured advisory views, and human-governed response controls. [Customer Dashboard](lab-24-business-guardian-customer-dashboard-mvp/README.md) · [Technician Portal](lab-29-technician-portal-mvp/README.md)
- **Trustworthy reporting and durable history:** Implemented evidence-backed incident reports, immutable Resolution Records, restart-persistent workflow state, and development-stage controlled backup and isolated restore. Reporting does not automatically close incidents. [Lab 27](lab-27-incident-reporting-and-resolution-records/README.md) · [Lab 24](lab-24-business-guardian-customer-dashboard-mvp/README.md)
- **Assessment and Microsoft integration:** Built evidence-backed security assessments and completed controlled-live validation of the read-only Microsoft 365 / Entra connector scope in a non-production tenant. Licensing-related visibility limits and unavailable evidence remained explicit; this was not production validation.
- **Windows endpoint evidence:** Validated bounded live Windows/Defender observation and customer-facing coverage reporting. Partial first-run visibility remained distinct from complete history, recurring monitoring, or a clean endpoint.
- **Installation and update delivery:** Successfully installed and updated Business Guardian in an isolated development VM, verified installed files against accepted releases, and preserved protected state and configuration during the update.

The installation/update checkpoint left the service stopped and disabled. It did not establish successful runtime activation of that installation, customer deployment, or production readiness. Earlier lab action and service observations remain separate historical evidence. AI remains advisory, and no unrestricted remediation authority is claimed.

Project Athenaeum remains complete through Lab 29. Later product implementation and detailed operational evidence remain private.

---

# Completed Labs

## Foundation

### [Lab 01: Documentation Setup](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-01-documentation-setup/README.md)

Before building technical labs, I created the documentation system that would support everything afterward.

Lab 01 established the folder structure, screenshot naming system, documentation templates, and portfolio workflow used throughout Project Athenaeum.

---

### [Lab 02: VirtualBox CyberLab](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-02-virtualbox-cyberlab/README.md)

Built the first isolated cybersecurity environment using Kali Linux and Metasploitable 2.

Both systems were configured with persistent addresses on the private `CyberLab` network and validated with successful bidirectional connectivity.

This became the safe environment for later networking and security testing.

---

### [Lab 03: Linux Fundamentals](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-03-linux-fundamentals/README.md)

Worked through practical Linux administration from the command line.

The lab covered navigation, file management, permissions, searching, process monitoring, background processes, file removal, and troubleshooting package updates inside the isolated environment.

---

### [Lab 04: Windows Fundamentals](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-04-windows-fundamentals/README.md)

Moved the project into Windows administration and troubleshooting.

The lab explored System Information, Task Manager, Event Viewer, Windows Security, PowerShell, networking, firewall configuration, device health, and Windows Update.

---

## Security Testing and Networking

### [Lab 05: DVWA Web Security](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-05-dvwa-web-security/README.md)

Used DVWA inside the isolated lab to perform authorized web-security testing.

The lab explored command injection and SQL injection, compared different application security levels, and documented both offensive observations and defensive recommendations.

---

### [Lab 06: Nmap Networking Basics](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-06-nmap-networking-basics/README.md)

Used Nmap to answer a basic but important security question:

**What is actually reachable on the network?**

The lab covered host discovery, service and version detection, targeted port scanning, operating-system detection, aggressive scanning, and saved scan results against an authorized vulnerable target.

---

### [Windows 11 VM Imaging and Recovery with Clonezilla](supplemental-labs/windows-vm-imaging-clonezilla/README.md)

Lab 06 showed me how to tell what was reachable on a network. Before getting into the Business Guardian story, there’s a different kind of question worth asking: **If a Windows workstation lost its drive, could I get it back?**

I took a clean copy of my A+ troubleshooting VM, captured the Windows disk with Clonezilla, and restored it to a blank disk in a separate VM. Then I disconnected the backup disk and booted Windows from the restored drive. The real payoff was seeing the test file back on the desktop and watching PowerShell return the exact same SHA-256 hash.

This was a separate recovery exercise. Lab 07 is where I started building the isolated small-business environment that became Business Guardian.

---

# Building the Business Guardian Lab

### [Lab 07: BusinessGuardianLab Network Setup](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-07-businessguardianlab-network-setup/README.md)

Created a second isolated environment designed around a small-business security scenario.

The Windows 11 workstation was placed on the private `BusinessGuardianLab` network, isolated from the internet, given a persistent address, tested, and preserved with a recovery snapshot.

This became the foundation for the Wazuh monitoring environment.

---

### [Lab 08: Wazuh Monitoring Server Setup](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-08-wazuh-monitoring-server-setup/README.md)

Deployed a centralized Wazuh monitoring server.

The server was configured with separate NAT and isolated-network interfaces, persistent addressing, validated Wazuh services, and local dashboard access through VirtualBox port forwarding.

At this point, Project Athenaeum moved from individual system exercises into an actual monitored security environment.

---

### [Lab 09: Wazuh Windows Agent Deployment](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-09-wazuh-windows-agent-deployment/README.md)

Connected the Windows workstation to Wazuh.

The agent was installed, configured, troubleshot, registered with the monitoring server, and validated after temporary internet access was removed.

The result was a fully isolated Windows endpoint reporting security telemetry to a centralized monitoring server.

---

### [Lab 10: Wazuh Alert Review and AI Data Collection](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-10-wazuh-alert-review-ai-data-collection/README.md)

The monitoring environment was working.

The next question was:

**What can I do with the security data it produces?**

Lab 10 generated controlled Windows events, confirmed end-to-end Wazuh detection, examined alert details and structured JSON fields, and created sanitized security data for later Python processing.

That data became the bridge between the monitoring labs and the software-development phase of Project Athenaeum.

---

# From Alerts to Security Tooling

### [Lab 11: AI Alert Explainer MVP](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-11-ai-alert-explainer-mvp/README.md)

Built the first working Python security tool in Project Athenaeum.

The MVP reads sanitized Wazuh alert data, extracts important endpoint and rule information, interprets severity using deterministic logic, and produces analyst-oriented context and review steps.

The design deliberately keeps human verification between an alert and a security conclusion.

---

### [Lab 12: AI Alert Explainer Testing and Validation](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-12-ai-alert-explainer-testing-validation/README.md)

A tool working once was not enough.

Lab 12 tested the Lab 11 MVP against:

- Normal execution
- Output-file creation
- Missing files
- Empty files
- Missing fields
- Severity changes
- Restoration to the validated baseline

This lab established a rule that continues through the project:

**A feature is not treated as stable until its failure behavior is understood too.**

---

### [Lab 13: AI Alert Explainer v2 Requirements and Design](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-13-ai-alert-explainer-v2-requirements-design/README.md)

Instead of immediately writing more code, Lab 13 stopped and designed the next version first.

The design introduced:

- A vendor-neutral alert model
- Wazuh-to-normalized field mapping
- Platform-neutral severity
- Missing and malformed-data handling
- Multiple-alert processing
- Per-alert failure isolation
- Individual reports
- Batch summaries
- Five deterministic acceptance cases

The implementation target for Lab 14 was frozen before coding began.

---

### [Lab 14: AI Alert Explainer v2 Multiple Alert Processing](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-14-ai-alert-explainer-v2-multiple-alert-processing/README.md)

Security tools do not get to assume that every input will be clean.

Lab 14 moved from processing a single alert to handling a batch containing good data, incomplete data, malformed data, and unsupported content.

The processor:

- Discovered multiple alert files
- Normalized vendor-specific data
- Preserved source information
- Identified missing and malformed fields
- Isolated failures
- Generated individual reports
- Produced a batch summary
- Protected previous output from overwrite

The predetermined validation target was:

```text
5 discovered
2 processed normally
2 processed with warnings
1 failed validation
4 reports created
1 batch summary
```

The implementation matched that target exactly.

A second run reproduced the result without overwriting the first.

**Validation: PASS**

---

# Private Business Guardian Milestone

## Live Wazuh Evidence Validation

At this stage, some Business Guardian development moved into a separate private repository.

The goal was no longer just to process sanitized examples. I wanted to know whether the architecture could retrieve evidence from the actual lab.

A private read-only Wazuh evidence connector was tested against both the Wazuh Server API and indexed alert data.

Results:

- Both evidence paths successfully returned live lab security data
- 257 automated tests passed
- A real Wazuh compatibility issue was discovered during live testing
- The issue was corrected and regression-tested
- GitHub Actions passed after the correction
- Final live validation returned `PASS`

The proprietary connector implementation, investigation system, production policy logic, action-selection logic, and other product-level Business Guardian components remain private.

Project Athenaeum records only the sanitized milestone.

---

# Creating Persistent Security Records

### [Lab 15 — Alert Records, Validation, and Traceability](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-15-alert-records-validation-traceability/README.md)

Alerts are temporary events.

A security workflow needs something more durable.

Lab 15 introduced structured vendor-neutral alert records that can preserve an alert's identity as it moves through later security decisions.

Each processable alert receives a non-sensitive `AR-...` identity while preserving:

- Original source alert ID
- Source event timestamp
- Separate ingestion timestamp
- Normalized severity
- Validation outcome
- Missing fields
- Validation notes
- Processing history
- Source traceability

The same controlled five-alert validation set was used.

Results:

```text
5 discovered
2 processed normally
2 processed with warnings
1 failed validation
4 alert records created
```

Missing data remained missing rather than being invented.

Malformed severity remained preserved while normalized severity safely became `UNKNOWN`.

Unsupported content failed without stopping the other alerts.

A second run reproduced the same results while preserving the first-run output.

**Final validation: PASS**

---

# Deciding What Happens Next

### [Lab 16 — Alert Triage and Decision Logic](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-16-alert-triage-decision-logic/README.md)

Security alerts rarely arrive with perfect information.

Some match conditions we understand. Some are missing evidence. Some look unusual. Others simply do not support a confident conclusion yet.

Lab 16 asked:

**How should a security system decide what happens next without guessing?**

The lab adds a deterministic triage layer after the Lab 15 alert-record stage.

It preserves the original `AR-...` alert identity and creates a separate `TR-...` triage-decision identity.

Supported classifications are:

- `KNOWN_COMMON`
- `INSUFFICIENT_DATA`
- `UNUSUAL`
- `UNKNOWN`

Supported next-stage routing includes:

- `POLICY_EVALUATION`
- `INVESTIGATION`
- `HUMAN_REVIEW`
- `NO_ACTION_YET`

The controlled validation produced:

```text
5 records processed

2 KNOWN_COMMON
1 INSUFFICIENT_DATA
1 UNUSUAL
1 UNKNOWN

2 POLICY_EVALUATION
3 INVESTIGATION
0 failures
```

A second complete execution reproduced the same classification and routing totals while preserving the original alert identities and generating new triage-decision identities.

**Final validation: PASS**

One of the most important results from this lab is simple:

> A HIGH-severity alert is not automatically malicious, and a LOW-severity alert is not automatically safe.

Severity is evidence.

It is not a verdict.

Lab 16 intentionally stops at decision routing. It does not authorize remediation, execute defensive actions, verify fixes, or mark an alert resolved.

---

# Deciding Whether a Response Is Allowed

### [Lab 17 — Policy Evaluation and Approval Logic](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-17-policy-evaluation-approval-logic/README.md)

Lab 16 could decide where a security condition should go next.

That created another question:

**If a response is proposed, is the system actually allowed to do it?**

Lab 17 adds a deterministic policy-evaluation and approval-control layer between triage and future defensive execution.

The workflow now preserves four separate decision identities:

```text
Alert Record
    AR-...
      ↓
Triage Decision
    TR-...
      ↓
Policy Decision
    PD-...
      ↓
Approval Record
    AP-...
    when required
```

The lab demonstrates four final workflow states:

```text
READY_FOR_ACTION
AWAITING_APPROVAL
INVESTIGATION
NO_ACTION_AUTHORIZED
```

The distinction is critical:

> **Detection is not authorization. Triage is not authorization. Severity is not authorization. A recommendation is not authorization.**

Lab 17 uses a deliberately small sanitized demonstration policy to test several control paths:

- A low-risk supported action that is pre-authorized
- A medium-risk action requiring explicit human approval
- Pending approval
- Approved approval
- Denied approval
- Investigation-lane protection
- Explicit prohibition
- Unsupported-action denial
- Fail-closed fallback behavior

Seven controlled inputs were defined before implementation.

The frozen and observed results matched exactly:

```text
Policy inputs discovered: 7

AUTHORIZED: 1
REQUIRES_APPROVAL: 3
DEFERRED_TO_INVESTIGATION: 1
NOT_AUTHORIZED: 2

Approval records created: 3

PENDING: 1
APPROVED: 1
DENIED: 1

READY_FOR_ACTION: 2
AWAITING_APPROVAL: 1
INVESTIGATION: 1
NO_ACTION_AUTHORIZED: 3

Policy Decision records created: 7
Failed: 0
```

A second complete execution reproduced the same policy, approval, and workflow results.

Across the two runs:

```text
14 Policy Decision records
 6 Approval Records
 2 batch summaries
22 total output files
```

Original `AR-...` and `TR-...` identities remained unchanged.

New `PD-...` and `AP-...` identities were generated for the new processing run.

Previous output remained intact.

**Final technical validation: PASS**

Lab 17 also confirmed that:

- Missing approval never becomes approval
- HIGH severity does not create authorization
- LOW severity does not automatically mean safe
- AI output cannot grant authorization
- Unsupported behavior fails closed
- Investigation cannot be bypassed by a requested action
- Prohibited actions cannot become ready
- Approval-required actions cannot become ready without explicit approval
- Policy evaluation does not mark the security condition resolved
- No defensive action was executed

Most importantly:

```text
READY_FOR_ACTION
```

means the demonstrated policy and approval requirements have been satisfied.

It does **not** mean the response was executed.

Lab 17 establishes the authorization boundary.

Execution remains a separate future layer.

---

# Proving the Live Evidence Path

### [Lab 18 — Controlled Adversary Simulation and End-to-End Detection Validation](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-18-controlled-adversary-simulation-end-to-end-detection-validation/README.md)

Labs 15–17 proved the record, triage, policy, and approval layers with controlled data. Lab 18 tested whether the existing architecture could preserve the same boundaries when processing live evidence from the isolated lab.

The validated path was:

```text
Kali controlled source
      ↓
Windows endpoint evidence
      ↓
Wazuh detection and traceability
      ↓
Business Guardian read-only collection
      ↓
Investigation workflow
      ↓
HUMAN_REVIEW_REQUIRED
```

Two independent, timestamped canary runs produced materially consistent results. Wazuh preserved source and agent traceability, the private Business Guardian investigation slice collected the supporting evidence read-only, and the workflow stopped at human review.

The existing private validation baseline remained **264/264 tests passed**.

Lab 18 also confirmed the safety boundary:

- `COLLECTED` means evidence was retrieved, not interpreted
- Severity does not authorize action
- No remediation or action execution occurred
- No condition was marked resolved
- Transient listeners, tunnels, and tokens were cleared
- The three-VM Hyper-V environment remained stable after testing

**Final technical validation: PASS**

No Business Guardian source code, connector internals, credentials, certificates, raw evidence, or proprietary investigation logic are published in this repository.

---

# Defining the Controlled Execution Boundary

### [Lab 19 — Controlled Action Execution Boundary: Requirements, Safety Contracts, and Validation Design](https://github.com/ajchapa80/project-athenaeum/blob/main/lab-19-controlled-action-execution-boundary-requirements-safety-contracts-validation-design/README.md)

Lab 18 proved that live evidence could reach investigation safely. Lab 19 addressed the next architectural question before any execution code was written:

> What must be proven before an eligible, approved security response may execute, and what evidence is required before any condition may be marked resolved?

Lab 19 froze a vendor-neutral execution contract beginning at the existing `READY_FOR_ACTION` boundary:

```text
READY_FOR_ACTION
      ↓
Execution Validation
      ↓
Controlled Execution
      ↓
Independent Verification
      ↓
Rollback and Rollback Verification When Required
      ↓
Outcome / Audit
      ↓
Resolution Eligibility
```

The design preserves the complete record chain:

```text
AR → TR → PD → AP → AQR → EXR → VR → optional RBR → OAR
```

Twenty-two deterministic tabletop cases confirmed that missing or stale approval, invalid targets, unsupported actions, duplicates, failed or inconclusive verification, and rollback failures remain blocked and auditable.

Lab 19 is design-only. It created no action consumer, executor, adapter, remediation capability, or resolved condition. Successful rollback proves reversal of an attempted change; it does not prove that the original security condition was resolved.

**Final design validation: PASS — DESIGN CONTRACT ONLY**

---

### [Lab 20 — Synthetic Controlled Action Orchestration and Independent Verification](lab-20-synthetic-controlled-action-orchestration-independent-verification/README.md)

Status: Completed and published

Implemented and validated a private synthetic/in-memory controlled-action orchestration layer governed by fail-closed validation, authorization and target checks, duplicate-execution protection, independent verification, rollback handling, rollback verification, append-oriented audit history, and strict resolution-eligibility enforcement.

Public evidence documents the architecture, safety contract, validation methodology, representative sanitized outcomes, and test results without exposing proprietary implementation logic.

Validation milestone:

- 29/29 Lab 20-specific tests passed
- 22/22 frozen validation cases passed
- 293/293 full Business Guardian regression tests passed
- No live endpoint remediation occurred

---

### [Lab 21 — Controlled Live-Action Readiness Requirements and Design](lab-21-controlled-live-action-readiness-requirements-design/README.md)

Status: Completed and published

Defined and tabletop-validated the safety contract required before
Business Guardian may progress from synthetic controlled actions toward
a narrowly scoped, human-approved action against an authorized test
endpoint.

Introduced the conceptual Live Action Readiness Record (LAR) and
readiness outcomes READY, NOT_READY, and REQUIRES_HUMAN_REVIEW.

Validated authoritative target identity, separate target authorization,
approval freshness and binding, pre-execution revalidation,
environmental drift handling, controlled adapter contracts, independent
verification readiness, rollback readiness, duplicate-request
protection, explicit human control, and append-oriented audit history.

Frozen tabletop validation: 24/24 cases passed.

Design-only milestone:

- 0 live endpoint actions
- 0 VMs accessed
- 0 endpoint modifications
- 0 production action adapters created
- 0 live rollback actions

Overall result:
PASS — LIVE-ACTION READINESS CONTRACT VALIDATED BY DESIGN

---

### [Lab 22 — First Controlled Live Defensive Action and Independent Verification](lab-22-first-controlled-live-defensive-action-independent-verification/README.md)

Status: Completed and published

Validated the first real, narrowly scoped Business Guardian defensive change on
one authorized isolated Windows test endpoint. Phase A confirmed the exact
target, isolated environment, temporary firewall rule, and required enabled
pre-state, then stopped at `REQUIRES_HUMAN_REVIEW` /
`EXPLICIT_APPROVAL_REQUIRED` without executing an action.

After explicit human approval, Phase B used the existing controlled
orchestration path to perform the single allowlisted
`DISABLE_FIREWALL_RULE` action. Execution completed successfully, and a fresh
independent observation—not the executor's return value—confirmed the expected
state before the workflow reached `RESOLUTION_ELIGIBLE`.

Validation milestone:

- 10/10 focused production-assembly tests passed
- 120/120 complete Lab 22 tests passed
- 16/16 frozen Lab 22 scenarios passed
- 413/413 full private regression tests passed
- No automatic retry, arbitrary remote shell, AI authorization, or production/customer systems
- Temporary rule manually restored after the lab as cleanup, not product rollback

Overall result:
PASS — FIRST CONTROLLED LIVE DEFENSIVE ACTION EXECUTED ON AN AUTHORIZED ISOLATED TEST ENDPOINT AND INDEPENDENTLY VERIFIED

---

### [Lab 23 — Business Guardian Operator Dashboard Requirements and UX Design](lab-23-business-guardian-operator-dashboard-requirements-and-ux-design/README.md)

Status: Completed and published

Translated the validated Business Guardian safety workflow into a complete
operator-facing UX baseline for small-business users. Designed 18 desktop and
tablet or narrow-laptop artboards across nine product areas, including alert
review, investigation, human approval, controlled action progress, independent
verification, reporting, audit history, system health, and settings.

The design keeps recommendation, authorization, execution, verification, and
final outcome separate; uses progressive disclosure for technical evidence; and
does not claim that a production dashboard or backend integration was
implemented.

Overall result:
PASS — COMPLETE BUSINESS GUARDIAN OPERATOR UX BASELINE DESIGNED, REVIEWED FOR SAFETY AND CONSISTENCY, BRANDED, AND PRESERVED FOR IMPLEMENTATION

---

### [Lab 24 — Business Guardian Customer Dashboard MVP](lab-24-business-guardian-customer-dashboard-mvp/README.md)

Status: Completed and published

Completed and validated the first integrated Business Guardian customer dashboard MVP with organization-scoped access, server-side least privilege, security-source and Managed Asset administration, exact manual source-scoped Asset correlation, durable workflow state, restart persistence, customer-safe history and auditing, and explicit human verification and closure boundaries.

The public portfolio preserves the architecture, customer workflow, security boundaries, and authoritative validation results without publishing private implementation code or proprietary internal details.

Validation milestone:

- Phase 14: 8/8 PASS
- Phase 13: 60/60 PASS
- Phase 12: 45/45 PASS
- Phase 11: 41/41 PASS
- Dashboard suite: 442/442 PASS
- Full private regression: 855/855 PASS

Overall result:
PASS — LAB 24 CUSTOMER DASHBOARD MVP COMPLETED, INTEGRATED, VALIDATED, AND PUSHED

---

### [Lab 25 — Business Guardian Response Action Framework Requirements & Design](lab-25-business-guardian-response-action-framework-requirements-and-design/README.md)

Status: Completed and published

Designed and validated the requirements that Business Guardian must satisfy before a proposed defensive action can become executable. The framework separates administrative Asset context from authoritative technical target identity and requires deterministic pre-execution proof, least-privilege authorization, exact human-approval binding, duplicate and concurrency safety, durable reservation, independent verification, controlled rollback, and human-controlled closure.

Validation milestone:

- 20 security invariants passed
- 14 conceptual contracts passed
- 10 mandatory pre-execution proof checks passed
- 6 least-privilege permissions defined
- 5 action-risk classes defined
- 25/25 deterministic design and acceptance cases passed
- 15-condition Lab 26 entry gate passed

The 25-case design permitted dispatch in 2 cases and denied dispatch in 23 cases. Lab 25 did not implement live remediation or begin Lab 26.

Overall result:
PASS — BUSINESS GUARDIAN RESPONSE ACTION FRAMEWORK DESIGNED AND VALIDATED

---

### [Lab 26 — First Dashboard-Controlled Defensive Action](lab-26-first-dashboard-controlled-defensive-action/README.md)

Status: Completed and published

Validated Business Guardian's first dashboard-controlled defensive action against an authorized isolated Windows test workstation. The workflow required all ten deterministic proof checks, exact human approval, a durable reservation, and at-most-once dispatch before disabling one exact pre-existing firewall rule.

Independent observation confirmed the Disabled state before resolution eligibility. The alert did not close automatically. A separately authorized rollback was dispatched exactly once and independently verified the rule's restoration to its original Enabled state.

Validation milestone:

- Initial Lab 26 targeted validation: 41/41 PASS
- Focused timing-correction validation: 52/52 PASS
- Complete dashboard validation: 494/494 PASS
- Historical full private regression: 896/896 PASS
- PG-01 through PG-10: ALL PASS for action and rollback
- Exactly one action dispatch and one rollback dispatch
- Final firewall-rule state: Enabled

Overall result:
PASS — FIRST DASHBOARD-CONTROLLED DEFENSIVE ACTION COMPLETED, INDEPENDENTLY VERIFIED, AND SAFELY ROLLED BACK

---

### [Lab 27 — Incident Reporting & Resolution Records](lab-27-incident-reporting-and-resolution-records/README.md)

Status: Completed and published

Implemented and validated an organization-scoped reporting layer that turns authoritative lifecycle evidence into deterministic Incident Detail Reports, immutable Resolution Records, and customer-friendly summaries without creating a second competing source of truth.

Finalized Resolution Records remain immutable; corrections create superseding revisions, reopening creates additive history, and report generation cannot close an alert. Organization isolation, separately authorized human closure, auditability, uncertainty, and the distinction between human findings, deterministic decisions, and AI advisory content remain preserved.

Validation milestone:

- Initial focused Lab 27 validation: 32/32 PASS
- Affected dashboard validation: 526/526 PASS
- Full private regression: 939/939 PASS
- Targeted customer-summary correction: 12/12 PASS
- Complete focused Lab 27 validation: 42/42 PASS
- Final CI unittest discovery: 907/907 PASS
- Dedicated Lab 27 pytest: 42/42 PASS
- Overall GitHub Actions workflow: SUCCESS

Overall result:
PASS — INCIDENT REPORTING AND IMMUTABLE RESOLUTION RECORDS IMPLEMENTED AND VALIDATED

---

### [Lab 28 — Technician Portal Requirements & UX Design](lab-28-technician-portal-requirements-and-ux-design/README.md)

Status: Completed and published

Designed and froze the technician-facing portal architecture for multi-customer security operations. The design uses persistent active-customer context, an evidence-left and AI-right Incident Workspace, structured advisory Copilot presentation, governed Response Action preparation, explicit human approval, audit history, and high-level fleet and update concepts.

Validation milestone:

- 19/19 major screen contracts completed
- 37/37 reusable component definitions completed
- 50/50 deterministic UX and design acceptance cases passed
- 17/17 Lab 29 entry-gate conditions satisfied
- 8/8 core technician journeys defined

The design follows the principles **Instrument panel, not dashboard** and **Cybersecurity aesthetic without cybersecurity clutter**. It includes no AI Execute control and keeps proposal, approval, execution, independent verification, rollback, resolution eligibility, and human closure separate.

Overall result:
PASS — TECHNICIAN PORTAL REQUIREMENTS AND UX DESIGN COMPLETED, FROZEN, AND VISUALLY VALIDATED

---

### [Lab 29 — Technician Portal MVP](lab-29-technician-portal-mvp/README.md)

Status: Completed and published

Implemented and validated the high-fidelity Technician Portal designed in Lab 28. The MVP provides authenticated technician access, server-authoritative organization context, tenant-aware incident work, structured AI advisory assistance, governed Response Action preparation and approval, controlled execution of one fixed defensive lab capability, independent verification, separately governed rollback, customer-safe audit history, and final safe-state restoration.

The authority model remains explicit: **AI may propose; authorized human and policy approve; deterministic Business Guardian controls execute and verify.** The incident did not close automatically, and the live validation produced exactly one forward dispatch and one separately approved rollback dispatch.

Validation milestone:

- Focused Lab 29 validation passed
- Lab 26 and Lab 27 behavior remained intact
- Tenant isolation and stale-context protection passed
- Action idempotency and rollback governance passed
- Audit projection and customer-safe filtering passed
- Final private CI: 1,014/1,014 discovered tests passed
- Lab 27 workflow pytest step passed

Overall result:
PASS — TECHNICIAN PORTAL MVP IMPLEMENTED, INTEGRATED, AND VALIDATED

---

# Where Project Athenaeum Stands Today

Project Athenaeum is complete and published through **Lab 29 — Technician Portal MVP**.

Labs 01–28 status: Completed and published

Lab 29 status: Completed and published

Lab 29 is the latest public numbered lab milestone. The numbered Business Guardian lab sequence is complete and will not continue by default as Labs 30, 31, 32, and beyond.

The technical progression now looks like this:

```text
Security Event
      ↓
Collect Alert Data
      ↓
Normalize and Validate
      ↓
Create Persistent Alert Record
      ↓
Preserve Traceability
      ↓
Triage the Condition
      ↓
Route to the Next Security Stage
      ↓
Evaluate Policy
      ↓
Require Approval When Necessary
      ↓
Determine Action Eligibility
      ↓
Validate Live Evidence End to End
      ↓
Route Conservatively to Human Review
      ↓
    Define the Controlled Execution Safety Contract
      ↓
Validate Synthetic Execution and Independent Verification
      ↓
Define Live-Action Readiness
      ↓
Execute One Human-Approved Controlled Action
      ↓
Independently Verify Before Resolution Eligibility
      ↓
Design the Operator-Facing Dashboard Experience
      ↓
Implement the Customer Dashboard MVP
      ↓
Design the Response Action Framework
      ↓
Execute and Verify One Dashboard-Controlled Action
      ↓
Create Incident Reports and Immutable Resolution Records
      ↓
Design the Technician Portal Experience
      ↓
Implement and Validate the Technician Portal MVP
```

Labs 11–12 established and validated the first alert-processing MVP.

Lab 13 designed the next architecture.

Lab 14 proved deterministic multiple-alert processing.

Lab 15 added persistent alert identity and traceability.

Lab 16 added deterministic triage and decision routing.

Lab 17 added deterministic policy evaluation, approval control, fail-closed authorization behavior, and separate Policy Decision and Approval Record identities.

Lab 18 validated the live read-only evidence path twice and preserved the no-action, no-resolution boundary.

Lab 19 defined and tabletop-validated the contracts required before future controlled execution, verification, rollback, audit, or resolution eligibility.

Lab 20 implemented and validated synthetic controlled-action orchestration and independent verification.

Lab 21 defined and tabletop-validated the live-action readiness boundary.

Lab 22 validated one explicitly authorized, narrowly scoped live defensive action and withheld resolution eligibility until a fresh independent observation succeeded.

Lab 23 translated those validated safety boundaries into a complete operator-facing requirements and UX design baseline without extending production execution capability.

Lab 24 implemented and validated the organization-scoped customer dashboard MVP while preserving server-side authorization, evidence integrity, human verification and closure boundaries, and durable workflow history.

Lab 25 designed and validated the deterministic proof, authorization, reservation, verification, rollback, audit, and human-control requirements that must be satisfied before a proposed defensive action may become executable.

Lab 26 validated one dashboard-controlled defensive action with deterministic proof, exact authorization, durable reservation, at-most-once dispatch, independent verification, separately controlled rollback, and restoration to the original endpoint state.

Lab 27 implemented and validated organization-scoped incident reporting, immutable Resolution Records, deterministic customer summaries, additive correction and reopening history, and structured provenance for future governed learning.

Lab 28 designed and froze the multi-customer Technician Portal UX, including persistent customer context, evidence and advisory separation, governed response presentation, audit history, accessibility, and explicit human-authority boundaries.

Lab 29 implemented and validated that design as an integrated Technician Portal MVP with server-authoritative organization context, bounded AI advisory assistance, governed response actions, independent verification, separately approved rollback, customer-safe audit history, and no automatic incident closure.

Each layer extends the previous validated baseline instead of replacing it.

---

# Business Guardian Evolution

Project Athenaeum remains the public learning and proof path behind **Business Guardian**, the private product evolution of this work.

The product direction is vendor-neutral. Wazuh remains a useful development and security-data integration, and Hyper-V remains part of the authorized validation environment, but neither defines the full platform architecture. Business Guardian separates high-level integration responsibilities across **Connectors**, **Observers**, **Adapters**, and **Independent Verifiers** so that future systems can be added without rebuilding the core investigation, authorization, verification, recovery, audit, and incident-lifecycle foundations.

Current sanitized product progress includes:

- A customer-facing **Initial Security Assessment** composition
- Separate customer-safe and technician-safe AI advisory hooks
- A read-only **Microsoft 365 / Entra** connector foundation with synthetic tests and controlled-live validation of its bounded scope in a non-production tenant; licensing-related visibility limits remain explicit, and production readiness is not established
- Bounded live **Windows/Defender** observation and customer coverage reporting, with partial first-run visibility distinguished from complete history or recurring monitoring
- Continued preparation for broader integrations such as additional Defender capabilities, optional Microsoft Sentinel, physical Windows and Windows Server systems, VMware, Linux, firewalls, Wazuh, Hyper-V, and other security or infrastructure platforms

## After Lab 29: From the portal to a Windows installer

Lab 29 showed what a technician could do in the portal. The next question I worked on was what it takes to get Business Guardian onto a clean Windows PC and be able to trust the result.

- **I brought the saved-report workflow into the reviewed build.** The report history, viewer, and print flow passed focused offline checks. The workflow stays off by default; that testing did not enable it for customers.
- **I built a fresh-install Windows MSI for review.** The Windows service host compiled and linked, and an automated package check matched all 430 packaged files to the expected paths and hashes. The test MSI still blocks installation. The package check proved what was inside it, not what happens when a customer runs it.
- **I tested what happens when setup is interrupted.** The automated checks covered cases such as missing installation records and changed state. They verified that setup stops and preserves what it found rather than cleaning up files it cannot safely identify. These were simulated checks, not a live rollback.

The next proof point for this candidate is a clean Windows install, followed by service startup and a live rollback test. The numbered Athenaeum labs still end at Lab 29; these are milestones from the private product work that followed.

The approved and frozen **Post-Lab-27 Architecture Checkpoint** remains an important historical design milestone. Later private work has formalized and extended the vendor-neutral product architecture while preserving its evidence, authority, isolation, verification, recovery, and audit boundaries.

These descriptions mark architecture and product foundations, not broad production deployment. The public status language remains deliberate:

- **LAB-PROVEN** — demonstrated within a documented Project Athenaeum lab
- **SYNTHETICALLY VALIDATED** — exercised with controlled non-production evidence
- **PRODUCT FOUNDATION** — implemented as a reusable private product capability
- **PRODUCTION-ORIENTED** — designed for production constraints but not claimed as production-validated
- **CONTROLLED-LIVE VALIDATED** — exercised only within the stated authorized non-production scope and evidence limits
- **PRODUCTION-VALIDATED** — not established by the controlled development and lab milestones summarized here

Customer-side and technician-side AI advisory hooks are implemented as product foundations. A production AI provider is not yet active, and governed learning AI remains future work. AI remains advisory: deterministic Business Guardian logic retains authority; consequential action still requires authorized human or policy approval, and independent verification remains separate from execution.

The current product lifecycle is:

```text
Discover
  → Observe
  → Normalize
  → Triage
  → Investigate
  → Correlate
  → Explain
  → Recommend
  → Authorize
  → Act
  → Verify
  → Recover
  → Report
  → Learn
```

This public repository does not contain the private implementation, proprietary schemas, prompt design, production policy logic, credentials, customer information, or integration internals.

---

# From Labs to Product Engineering

Project Athenaeum began with documentation discipline, IT fundamentals, networking, Linux and Windows administration, security testing, Wazuh monitoring, alert review, and Python security tooling. Across 29 labs, it progressed into normalized security records, traceability, deterministic triage, investigation, policy and approval, controlled execution, independent verification, rollback and recovery, incident reporting, customer and technician experiences, and vendor-neutral product architecture.

Those labs demonstrate more than a list of completed exercises. Together, they show a repeatable way to define boundaries, preserve evidence, test failure behavior, separate recommendation from authority, validate outcomes independently, and extend a trusted baseline without rebuilding it.

The numbered lab phase is complete because ongoing Business Guardian development has matured beyond a lab-by-lab learning structure. Continuing indefinitely as Lab 30, Lab 31, Lab 32, and so on would no longer describe the work accurately. Private development now follows **product engineering phases**, **integration milestones**, and **validation checkpoints**.

Project Athenaeum will remain public as the completed historical learning and proof path. It will be maintained for link corrections, minor factual corrections, navigation, portfolio references, and historical integrity. It is not the main repository for ongoing Business Guardian product engineering, and it is not being placed into GitHub's archived/read-only state.

Business Guardian continues privately. Meaningful future progress can still be shared publicly as sanitized, public-safe product milestones—for example, broader Microsoft or Defender coverage, cross-source correlation, production AI advisory, governed learning workflows, pilot readiness, a production-oriented typed remediation milestone, or major connector support. These are possible future milestone topics, not claims of completion or delivery commitments.

The public repository strategy is intentionally separated:

- **GitHub profile** — the front door and navigation point
- **Project Athenaeum** — the completed historical portfolio and validation journey
- **Private Business Guardian repository** — active product engineering
- **Future public repositories** — purpose-built standalone projects or sanitized product milestone showcases when there is meaningful public-safe work to share

No future repository name or delivery date is implied here. The same rules continue to apply: **Nothing gets built twice**, and **nothing is resolved until the result is verified**.

---

# How I Build

Project Athenaeum follows a simple development cycle:

## Build → Test → Validate → Document → Preserve → Extend

That means:

- Validated work is preserved rather than rebuilt unnecessarily
- Expected behavior is defined before implementation when practical
- Failure conditions are tested along with successful ones
- Stable baselines are preserved before adding new capabilities
- Security-platform-specific data is separated from reusable processing logic
- Missing information is identified rather than fabricated
- Alerts, logs, and external security data are treated as untrusted input
- Technical severity does not automatically determine maliciousness
- Recommendations do not automatically create authorization
- Approval is explicit when policy requires it
- Unsupported or uncertain behavior fails safely
- Core security decisions use deterministic, testable logic
- Consequential security actions remain appropriately human-controlled
- Nothing is treated as resolved until the result has been verified

---

# Public vs. Private Development

Project Athenaeum is the completed public proof-of-work repository and historical validation artifact.

It may contain:

- Sanitized portfolio labs
- Selected screenshots
- Portfolio-safe Python
- Controlled test data
- High-level architecture
- Testing methodology
- Validation results
- Public-safe policy demonstrations
- Technical lessons
- Professional-development progress

The private Business Guardian repository remains the active home for product-level development such as:

- Security-platform connectors
- Production triage logic
- Evidence orchestration
- Investigation workflows
- Production policy catalogs
- Customer and tenant permissions
- Business-risk logic
- Production approval workflows
- Defensive-action selection and execution
- Privileged integrations
- Remediation implementation
- Rollback mechanisms
- Verification mechanisms
- Audit systems
- Tenant/customer logic
- Sensitive configuration
- Proprietary architecture
- Commercial material

Future public-safe milestones may appear in separate, purpose-built repositories. The goal is to show meaningful technical progress publicly without publishing enough proprietary implementation detail to reproduce the commercial product.

---

# Home Lab

Project Athenaeum's historical labs used VirtualBox, while later authorized Business Guardian validation established Hyper-V as the current virtualization standard. The retained VirtualBox material documents the learning path rather than the universal product architecture.

The lab environment has included:

- Windows 11 host computer
- Oracle VirtualBox for the historical foundation labs
- Microsoft Hyper-V for later authorized isolated validation
- Kali Linux security workstation
- Ubuntu Linux practice virtual machine
- Metasploitable 2 vulnerable target
- Windows 11 administration workstation
- Wazuh monitoring server
- Active Wazuh Windows endpoint agent
- Isolated `CyberLab` network
- Isolated `BusinessGuardianLab` network
- NAT and internal-network segmentation
- Local Wazuh dashboard access
- Clean recovery snapshots for major deployment stages

All cybersecurity exercises are performed using personally owned or authorized systems inside controlled lab environments.

---

# Skills Demonstrated Across the Project

- Windows and Linux administration
- Virtual network deployment
- Nmap network and service discovery
- Authorized vulnerability testing
- Wazuh endpoint monitoring
- Windows event generation and analysis
- Security alert review
- JSON security-data processing
- Python automation
- Vendor-neutral data normalization
- Multiple-alert processing
- Missing and malformed-data validation
- Failure isolation
- Persistent alert records
- Source traceability
- Deterministic cybersecurity triage
- Evidence-quality-first decision logic
- Severity-independent classification
- Investigation and policy routing
- Policy evaluation
- Authorization-boundary design
- Human approval workflows
- Action-risk classification
- Fail-closed security controls
- Policy Decision records
- Approval Records
- `AR → TR → PD → AP` traceability
- Live endpoint-to-investigation traceability
- Read-only evidence-connector validation
- Controlled adversary-simulation design
- Sanitized evidence publication boundaries
- Audit-oriented decision history
- Automated testing
- Repeatability testing
- Non-destructive processing
- Output overwrite protection
- Technical documentation
- Security architecture planning

---

# Education and Development

- Bachelor of Science in Cybersecurity with a concentration in Project Management Fundamentals — completed 2026
- InfoSec Labs Pre-Security Fundamentals Certificate
- InfoSec Labs Alert Investigation Specialist training
- CompTIA A+: passed Core 1; currently studying for Core 2
- Continued SOC, SIEM, endpoint-monitoring, Python, networking, Windows, Linux, and IT support practice

---

# Professional Direction

My immediate goal is to move into an IT support, SOC analyst, cybersecurity support, or public-sector IT role where I can apply practical troubleshooting, documentation, endpoint-monitoring, security-analysis, and security-automation skills while continuing to grow technically.

Longer term, I want to take on deeper security and systems responsibilities while continuing to build practical cybersecurity tooling and automation.

Project Athenaeum also helped me develop a larger goal: building cybersecurity technology that can help smaller organizations understand what is happening in their environment, investigate security conditions, determine what responses are permitted, and eventually perform supported defensive actions when policy and authorization allow.

The system should not simply say that something was fixed.

It should be able to prove it.

---

Project Athenaeum started as a way to prove I could build and document the fundamentals. It evolved into a structured engineering journey that taught me how to investigate, validate, authorize, execute, verify, recover, and preserve security outcomes. The numbered lab phase is complete. The work continues.
