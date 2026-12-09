# JL Cross-Audit Harness — Use Case Model

Applies to release **V2.3** (audit prompt 1.3.1, bridge 1.2.1). This document describes what the harness does from the outside: who uses it, what they get from it, and how it behaves when something goes wrong. It follows the use case forms from ISOM5290 (base, elaborated and extending use cases).

It is documentation only. It sits outside `JL-Codex-CrossAudit-Portable/`, so it is not part of the agent package and the agent does not read it during an audit.

## Contents

1. [Use case diagram](#1-use-case-diagram)
2. [Actors](#2-actors)
3. [Use case list](#3-use-case-list)
4. [Use case descriptions](#4-use-case-descriptions)
5. [Modelling decisions](#5-modelling-decisions)
6. [How the model answers the presentation questions](#6-how-the-model-answers-the-presentation-questions)
7. [Slide-ready summary](#7-slide-ready-summary)

## 1. Use case diagram

![Use case diagram of the JL Cross-Audit Harness](use-case-diagram.png)

Source: [`use-case-diagram.svg`](use-case-diagram.svg). The system boundary is the harness itself: the Codex agent, its skill and constraint files, and the bridge script. Codex is inside the boundary, so it is not an actor.

## 2. Actors

### Internal Auditor

| | |
|---|---|
| **Actor Name** | Internal Auditor |
| **Type** | Primary, human |
| **Role Description** | A member of JL Insurance's internal audit team who reviews a proposed change to one of the company's AI systems. Starts the audit, supplies the case evidence, decides what may be sent outside the company and remains responsible for the audit judgment and sign-off. |
| **Actor Goals** | Get an evidence-grounded audit report on the proposed change. Know which findings are supported, which are inferences and what evidence is missing. Know where a human specialist must decide. |
| **Use Cases Involved with** | UC-001, EUC-001, EUC-002 |

### Evaluation Team Member

| | |
|---|---|
| **Actor Name** | Evaluation Team Member |
| **Type** | Primary, human |
| **Role Description** | A member of the team that maintains the harness. Keeps the audit criteria up to date, confirms the reviewers are reachable before a run and checks afterwards what the harness actually sent and received. |
| **Actor Goals** | Confirm both external reviewers are ready before an audit. Verify that the reviewers received the same evidence and no Codex findings. Assess how much each reviewer contributed. |
| **Use Cases Involved with** | UC-002, UC-003 |

### Qwen API

| | |
|---|---|
| **Actor Name** | Qwen API |
| **Type** | Secondary, external system |
| **Role Description** | A commercial model service that the harness calls to obtain an independent review of the case evidence. Instructed to search broadly for relevant risks, omissions and overlooked positive controls. |
| **Actor Goals** | None of its own; it supports UC-001. |
| **Use Cases Involved with** | UC-001 |

### DeepSeek API

| | |
|---|---|
| **Actor Name** | DeepSeek API |
| **Type** | Secondary, external system |
| **Role Description** | A second commercial model service called in parallel with Qwen. Instructed to review sceptically: alternative explanations, false positives and excessive assurance. |
| **Actor Goals** | None of its own; it supports UC-001. |
| **Use Cases Involved with** | UC-001 |

## 3. Use case list

| ID | Use case | Actors | Brief description |
|---|---|---|---|
| UC-001 | Run Cross-Audit of an AI System Change | [P] Internal Auditor, [S] Qwen API, [S] DeepSeek API | The auditor supplies a case package. The system forms its own assessment, obtains two independent external reviews of the same evidence, rules on every candidate finding against the primary sources and delivers an audit report and PDF. |
| UC-002 | Check Reviewer Configuration | [P] Evaluation Team Member | Before an audit, the member confirms that both external reviewers have a model, a key and a valid address configured. Nothing is sent to the reviewers. |
| UC-003 | Review Communication Trace | [P] Evaluation Team Member | After an audit, the member inspects the record of what was sent to and received from each reviewer and compares it with the final report. |
| EUC-001 | Designate Official Live Assessment | [P] Internal Auditor | Optional. Marks the run as the official live assessment so that the first completed report is preserved as the original. |
| EUC-002 | Retain Communication Trace | [P] Internal Auditor | Optional. When the auditor allows the case material to be kept locally, the system records the latest run's requests and responses for later human review. |

## 4. Use case descriptions

### UC-001 Run Cross-Audit of an AI System Change (elaborated)

| | |
|---|---|
| **Use Case ID** | UC-001 |
| **Use Case** | Run Cross-Audit of an AI System Change |
| **Actors** | [P] Internal Auditor, [S] Qwen API, [S] DeepSeek API |
| **Description** | Auditor supplies the case package for a proposed AI system change. System assesses it independently, obtains two independent external reviews of the same primary evidence, rules on each candidate finding against that evidence and delivers an audit report with a PDF copy. |
| **Pre-conditions** | The Codex app is in Local mode with the harness folder open, and a new chat is displayed. |
| **Post-conditions** | The complete audit report is shown in the chat. Unless export failed, a new timestamped PDF is saved under `reports/` and earlier reports are unchanged. The report header states whether the run was practice or live and whether the cross-audit is COMPLETE or INCOMPLETE. |
| **Priority** | High |

**Flow of Events**

1. Auditor attaches the launcher `AUDIT_RUN.txt` and the case package to the new chat and sends them with an empty message body.
2. System reads the launcher and loads the runtime contract, skill, company background, audit criteria, workflow and report template.
3. If the launcher is unreadable or attached more than once
   - 3.1 System asks Auditor for a single readable copy
   - 3.2 Go back to step 1
4. If no case material was supplied with the launcher
   - 4.1 System confirms that the launcher is loaded and waits
   - 4.2 Auditor supplies the case package in the same chat
5. If Auditor designates the run as the official live assessment, extend to EUC-001
6. System inventories the case files, extracts any archive safely, assigns neutral source IDs (`BG-01`, `DOC-001`, …) and records a source manifest.
7. If a file is unreadable or an archive member is unsafe
   - 7.1 System records the file as excluded, with the reason, in the source manifest
8. If the readable material does not establish which change is being audited
   - 8.1 System tells Auditor which evidence is missing
   - 8.2 Go to step 27
9. System identifies the proposed change against the JL baseline and selects the audit procedures that fit the case.
10. System verifies material claims locally (for example, by recalculating workbook figures) and records the method, inputs and results.
11. System records its independent provisional findings.
12. System asks Auditor to approve sending the case evidence to Qwen and DeepSeek and replacing the previous run's logs.
13. Auditor answers the request.
14. If Auditor does not approve
    - 14.1 System records both reviewers as not authorised and labels the audit INCOMPLETE CROSS-AUDIT
    - 14.2 Go to step 21
15. System builds one source packet that contains only the primary sources and validates it.
16. If the packet exceeds the bridge's capacity
    - 16.1 System reports the blocker and labels the audit INCOMPLETE CROSS-AUDIT
    - 16.2 Go to step 21
17. If Auditor has authorised local retention of the case material, extend to EUC-002
18. System sends the same packet to Qwen API and DeepSeek API in parallel.
19. Qwen API and DeepSeek API each return an independent structured review.
20. If either review is missing, failed, truncated or unusable
    - 20.1 If the cause was an operational blocker that is now resolved and no retry has been made
      - 20.1.1 System runs the bridge once more with the same packet
      - 20.1.2 Go back to step 19
    - 20.2 System records each reviewer's actual status and labels the audit INCOMPLETE CROSS-AUDIT
21. System checks each reviewer's quoted evidence against the cited source and compares all available assessments in a reconciliation matrix.
22. System rules each candidate finding as accepted, qualified, rejected or unresolved on the primary evidence, and keeps supported minority findings.
23. System performs one critical challenge of the draft and corrects the deficiencies it can support.
24. System delivers the complete audit report in the chat, including findings, information gaps, human-review requirements and execution verification.
25. System exports the same report to a timestamped PDF under `reports/` and verifies the file.
26. If the export or its verification fails
    - 26.1 System discloses the failure and keeps the chat report as the deliverable
27. System removes its temporary files and reports the PDF path and completion status to Auditor.
28. Auditor reviews the report and its Execution Verification section before relying on it.

| | |
|---|---|
| **Alternative Flows** | Launcher unreadable or duplicated (step 3). Case material arrives later (step 4). Unreadable or unsafe file (step 7). No usable audit object (step 8). External disclosure not approved (step 14). Packet too large (step 16). Reviewer unavailable or response unusable (step 20). PDF export fails (step 26). |
| **Non-Functional Requirements** | 1. Each reviewer call times out after 300 seconds; the two calls run in parallel. 2. The source packet is limited to 500,000 characters and the request to 4 MB; the system refuses to truncate silently. 3. Neither reviewer receives Codex's findings, the other reviewer's output or the harness prompts. 4. API keys are never written to the report, the chat or the logs. 5. Target for a complete run: about 10 minutes, to fit the live-assessment session; confirm by timing a run on the sample case. |
| **Assumptions** | 1. The harness runs on Windows x64 from a writable folder, using the bundled Python runtime. 2. Valid Qwen and DeepSeek keys exist at the configured local paths and the network reaches both providers. 3. The case material is fictional or sanitised. Real confidential or personal data needs separate, specific authorisation. 4. Human internal audit keeps the audit judgment and sign-off; management owns remediation and risk acceptance. |

### UC-002 Check Reviewer Configuration (base)

| | |
|---|---|
| **Use Case ID** | UC-002 |
| **Use Case** | Check Reviewer Configuration |
| **Actors** | [P] Evaluation Team Member |
| **Description** | Member confirms that both external reviewers are configured before an audit, without sending them anything. |
| **Pre-conditions** | A terminal is open at the harness root folder. |
| **Flow of Events** | 1. Member runs `run_bridge.cmd --check-config`. <br>2. System reads the configured key file for Qwen and for DeepSeek. <br>3. System displays, for each reviewer, the model name, whether a key is configured and whether the address is valid. <br>4. Member confirms that both reviewers show as ready. |
| **Post-conditions** | The readiness of both reviewers is displayed. No request has been sent and the previous run's logs are untouched. |
| **Alternative Flows** | A key file is missing, empty or has more than one line. The address is a placeholder or does not use HTTPS. |
| **Priority** | Medium |
| **Non-Functional Requirements** | The key value itself is never displayed. |
| **Assumptions** | The key file paths set in `tools/consult_models.py` match the machine the harness runs on. |

### UC-003 Review Communication Trace (base)

| | |
|---|---|
| **Use Case ID** | UC-003 |
| **Use Case** | Review Communication Trace |
| **Actors** | [P] Evaluation Team Member |
| **Description** | Member checks what the harness sent to and received from each reviewer in the latest run, and how those reviews were used in the final report. |
| **Pre-conditions** | An audit with the trace retained (EUC-002) has finished, and the folder `audit_logs/latest/` is open. |
| **Flow of Events** | 1. Member opens the execution summary. <br>2. System's record shows each reviewer's status, finding count, validation warnings, elapsed time and token usage. <br>3. Member compares the two request files to confirm both reviewers received the same source packet and no Codex findings. <br>4. Member compares each reviewer's raw response with the reconciliation log in the final report. <br>5. Member records what each reviewer contributed and any finding that was missed or wrongly rejected. |
| **Post-conditions** | Member has an evidence-based view of the run for the written evaluation. The trace is unchanged. |
| **Alternative Flows** | A trace file is missing because the run failed part-way. A response was too large and was saved as a partial file. |
| **Priority** | Medium |
| **Non-Functional Requirements** | Only people read the trace. The harness writes it and never reads it back or uses it as audit input. |
| **Assumptions** | The review happens before the next audit run, which clears the previous trace. The trace contains the full case text, so it is not uploaded to GitHub or shared. |

### EUC-001 Designate Official Live Assessment (extending)

| | |
|---|---|
| **Use Case ID** | EUC-001 |
| **Use Case** | Designate Official Live Assessment |
| **Actors** | [P] Internal Auditor |
| **Description** | Allows Auditor to mark a run as the official live assessment so the first completed report is kept as the original. Runs are treated as practice unless this is done. |
| **Use Cases being Extended** | UC-001 Run Cross-Audit of an AI System Change |
| **Flow of Events** | 1. Auditor states, when supplying the case package, that this run is the official live assessment. <br>2. System labels the report ORIGINAL LIVE AUDIT REPORT instead of practice. <br>3. System preserves the first completed report as the original. <br>4. If a later amendment is produced <br>&nbsp;&nbsp;&nbsp;4.1 System labels it REVISED LIVE AUDIT REPORT and leaves the original unchanged |
| **Alternative Flows** | NA |
| **Priority** | Medium |
| **Non-Functional Requirements** | NA |
| **Assumptions** | Auditor sends the launcher by itself first and makes the designation when supplying the case package. |

### EUC-002 Retain Communication Trace (extending)

| | |
|---|---|
| **Use Case ID** | EUC-002 |
| **Use Case** | Retain Communication Trace |
| **Actors** | [P] Internal Auditor |
| **Description** | Allows a record of the latest run's reviewer communication to be kept on the local machine for later human review. |
| **Use Cases being Extended** | UC-001 Run Cross-Audit of an AI System Change |
| **Flow of Events** | 1. System writes the source packet and its hash to `audit_logs/latest/`. <br>2. System writes each reviewer's request, raw response and parsed result. <br>3. If a saved body contains the reviewer's API key <br>&nbsp;&nbsp;&nbsp;3.1 System replaces the key with a redaction marker <br>4. System writes an execution summary with each reviewer's status, finding count, warnings, elapsed time and token usage. |
| **Alternative Flows** | A trace file cannot be written. |
| **Priority** | Low |
| **Non-Functional Requirements** | 1. Only the latest run is kept; there is no history. 2. HTTP headers, including the authorisation header, are never recorded. |
| **Assumptions** | Auditor has authorised local retention of the case material. A run with `--no-trace` skips this use case. |

## 5. Modelling decisions

- **One core use case.** The auditor has one goal, an audit report on a proposed change, so evidence discovery, the first pass, the external reviews, adjudication and reporting are steps of UC-001 and are not separate use cases.
- **No included use cases.** An included use case models identical behaviour shared by several base use cases. UC-001, UC-002 and UC-003 share none, so adding one would only split UC-001 into pieces.
- **PDF export is a step.** It is part of the normal run and cannot be skipped, so it is not an extending use case.
- **The two extending use cases are optional.** A run is complete without a live designation and without a retained trace.
- **Two reviewer actors.** Qwen and DeepSeek are shown separately because each has its own instructions, limits and failure status, and the report records them separately.
- **Reviewers are secondary actors.** They support the system and never start a use case. Their output is treated as a hypothesis to test, never as evidence.

## 6. How the model answers the presentation questions

| Question | Where the answer is |
|---|---|
| What steps does the agent follow when it audits a proposed change? | UC-001 steps 6–25 |
| How does the agent use evidence to assess a change? | UC-001 steps 6, 10, 21 and 22 |
| How does the agent handle exceptions? | UC-001 conditional flows at steps 3, 4, 7, 8, 14, 16, 20 and 26 |
| When does it call for human review? | UC-001 steps 12–13 (approval before anything leaves the company), step 24 (human-review requirements in the report) and step 28 |
| How does it check that findings are accurate and supported? | UC-001 steps 10 and 21–23 |
| What are the risks of using the agent, and how are they handled? | UC-001 steps 14, 16 and 20 (an incomplete cross-audit is labelled, never hidden); UC-003 (people check what the reviewers actually received and returned) |

## 7. Slide-ready summary

One diagram ([`use-case-diagram.png`](use-case-diagram.png)) and this condensed form of UC-001.

| | |
|---|---|
| **Use case** | UC-001 Run Cross-Audit of an AI System Change |
| **Actors** | [P] Internal Auditor · [S] Qwen API · [S] DeepSeek API |
| **Main flow** | 1. Auditor attaches the launcher and the case package. <br>2. System inventories the evidence and gives every source a neutral ID. <br>3. System assesses the change on its own and verifies key figures locally. <br>4. Auditor approves sending the evidence to the two reviewers. <br>5. System sends the same evidence to Qwen and DeepSeek in parallel; each returns an independent review. <br>6. System rules on every candidate finding against the primary sources. <br>7. System challenges its own draft once, then delivers the report and a PDF. <br>8. Auditor reviews the report before relying on it. |
| **Exceptions** | No usable audit object: the system says what is missing and stops. <br>Disclosure not approved, packet too large or a reviewer fails: the report is labelled INCOMPLETE CROSS-AUDIT and limited in scope. <br>PDF export fails: the chat report stands and the failure is disclosed. |
| **Human involvement** | Approval before evidence leaves the company; human-review requirements on every material finding; audit sign-off stays with internal audit. |
