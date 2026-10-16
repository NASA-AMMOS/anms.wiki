# 1. Agenda
1. [Agenda](#1-Agenda)
2. [Review Board](#2-Review-Board)
3. [Software Overview](#3-Software-Overview)
4. [Requirements](#4-Requirements)
5. [Improvements](#5-Improvements)
6. [Defect Corrections](#6-Defect-Corrections)
7. [Sustaining Activities](#7-Sustaining-Activities)
8. [Other](#8-Other)
9. [Additional Testing](#9-Additional-Testing)
10. [Test Case Explanations](#10-Test-Case-Explanations)
11. [Software Status](#11-Software-Status)
12. [Code Scanning and Disposition Status](#12-Code-Scanning-and-Disposition-Status)
13. [Open Defect Summary](#13-Open-Defect-Summary)
14. [Action Item Status](#14-Action-Item-Status)
15. [Deviations](#15-Deviations)

# 2. Review Board
| Role | Members | 
|--|--
| Review Board Chair | Jamie Seung Shin
| MGSS Chief Engineer | Michele Vogt
| MGSS SQA Engineer | Lila Baez
| MGSS Cybersecurity Engineer | Mike Pajevski
| ASEC/ASIS SE | Ken Gieselman
| MGSS MCS Product Owner | Kyran Owen-Mankovich
| MGSS System Test Lead	 | Miguel Arias
| MGSS Customer Support Lead | Scott Markham
| Task Manager | Madeline Farina
| Task Lead | Brian Sipos
| Test Lead | David Linko
| Other Stakeholders | Kathy Rockwell (NASA/DSN)

# 3. Software Overview
The Asynchronous Network Management System (ANMS) is a toolset to integrate a DTN Management Architecture (DTNMA) Manager with a Bundle Protocol (BP) Agent and provide user-facing tools to construct controls to remote Agents, as well as process and aggregate reports from Agents. Version 3 of ANMS is a refinement of capability and a synchronization with the latest IETF and CCSDS drafts. The v3.0 update includes an improved UI, defect fixes, usability enhancements, and sustainment updates.

Release documentation for the software can be found in the [ANMS docs repository](https://github.com/NASA-AMMOS/anms-docs).

In terms of deviations, there are a number of open tickets in the ANMS repository that are not included in the v3.0 release plan, due to how certain tasks were out of scope for this release.
Also note that as of 2024, CAMP and ACE are managed under a different Github organization and considered third-party libraries, so CAMP and ACE tickets were not included in the release plan or TRR.

In addition to the JPL-managed MGSS Controlling and Reference Documents (specifically v1.2, for SDR rev10 compliance), the following documents are being used for this release:

Document Title | DMS Doc and Revision ID | DMS Document Status
-- | -- | --
| ANMS TIP | DOC-002847 | Released 
| ANMS Release Plan | DOC-005111 Rev A | Released
| ANMS Concept of Operations for V0.1 | DOC-005437 | Released 
| ANMS Requirements (SRD) | DOC-005083 rev B | Released
| ANMS Architecture Design Document (ADD) | DOC-005089 | Released
| ANMS Software Design Document (SDD) | DOC-005445 | Released
| ANMS Interface Specification (SIS) | DOC-005446 rev B | In review
| ANMS Test Plan | DOC-005441 | In review
| ANMS Test Specification | DOC-005451 | In review
| ANMS Test Report | DOC-005453 | In review
| ANMS Release Description (RDD) | DOC-005454 | In review
| ANMS Product Guide | DOC-005444 rev C | In review
| ANMS User Guide | DOC-005443 rev C | In review

# 4. Requirements

This release contains no new or changed requirements.
The Test Report contains a full requirements traceability matrix.


# 5. Improvements

These improvements are issues identified by the label [`enhancement`](https://github.com/NASA-AMMOS/ANMS/issues?q=is%3Aissue%20milestone%3A%22ANMS%20v3.0.0%22%20label%3Aenhancement) in the source repository.

Issue ID|Description|Verification Procedure ID|Test Status
--:|--|--|:-:
1 | Investigate potential scalability bottlenecks | Regression | Pass
145 | Proxy Certificate handling cleanup for public distribution | Regression | Pass
177 | Consider Publishing CI-built Docker/Podman Containers to ghcr.io | ANMS_FUN_DPT_003 (Run Github CI/CD) | Pass
240 | ADM Upload Page should allow for multiple files | ANMS_FUN_ADM_002 (Upload New, Valid ADM) | Pass
247 | Container Build Size Optimization | Regression | Pass
267 | Improve Version reporting and tracking | Regression | Pass
268 | UI: Help Center | Regression | Pass
280 | Updating grafana to 12.0.0 | Regression | Pass
282 | Monitor Tab; Grafana UI Dashboard Enhancements | ANMS_EXP_DAP_001 (Default Displays) | Pass
283 | Consider switching Grafana from SQLITE to PostgreSQL and move initial config to provisioning files | Regression | Pass
292 | Core routes cleanup | Regression | Pass
295 | new configuration of transcoder | Regression | Pass
299 | Improve automated build test | Regression | Pass
317 | [ANMS-UI] Port UI from VUE to Angular | Regression | Pass
358 | [ANMS UI] General UI usability improvements | Regression | Pass


# 6. Defect Corrections

These defect corrections are issues identified by the label [`bug`](https://github.com/NASA-AMMOS/ANMS/issues?q=is%3Aissue%20milestone%3A%22ANMS%20v3.0.0%22%20label%3Abug) in the source repository.
Each defect correction was validated against the Regression suite, which includes specific associated verification procedure(s), if applicable.

Issue ID|Description|Verification Procedure ID|Test Status
--:|--|--|:-:
| 9 |  (Agents): Date Filter | ANMS_FUN_AGT_001 (Agent Information) | Passed |
| 18 |  ANMS_EXP_SYS_001 (User Profile): User Profile tabs | ANMS_EXP_SYS_00i1 (User Profile) | Passed |
| 42 |  ANMS_EXP_AGT_004 (Alerts): Alert IDs | ANMS_FUN_TCC_002 (Invalid Message Conversion)<br>ANMS_FUN_SYS_001 (System Status) | Passed |
| 185 |  anms-core failure | ANMS_FUN_ADM_004 (Valid Modifications to Existing ADM)<br>ANMS_FUN_ADM_005 (Invalid Modifications to Existing ADM) | Passed |
| 187 |  Improve initial default ADM load process | ANMS_FUN_ADM_001 (ADM Listing) | Passed |
| 206 |  update docs to include instruction on displaying version in UI | ANMS_EXP_DAP_001 (Default Displays)<br>ANMS_EXP_SYS_003 (Help Page) | Passed |
| 220 |  dtnma-tools agent and manager SchedulerRunner segfault | ANMS_FUN_BLD_002 (Generate Reports)<br>ANMS_FUN_AGT_001 (Agent Information) | Passed |
| 237 |  Status window for UI actions | ANMS_FUN_ADM_005 (Invalid Modifications to Existing ADM)<br>ANMS_EXP_BLD_001 (Navigation)<br>ANMS_FUN_AGT_002 (Manage Agents) | Passed |
| 245 |  Submit in build tab does not refresh table | ANMS_EXP_BLD_001 (Navigation) | Passed |
| 246 |  JS dependencies (Node, Vue, etc.) | ANMS_EXP_DAP_001 (Default Displays) | Passed |
| 253 |  UI has uncaught exception on failure to retrieve Agents listing | ANMS_FUN_AGT_002 (Manage Agents) | Passed |
| 255 |  ARI Transcoding Performance | ANMS_EXP_BLD_001 (Navigation)<br>ANMS_FUN_BLD_002 (Generate Reports) | Passed |
| 266 |  UI: Builder should better filter ARI dropdowns | ANMS_EXP_BLD_001 (Navigation)<br>ANMS_FUN_BLD_002 (Generate Reports) | Passed |
| 270 |  Caching sometimes causes build failures | ANMS_EXP_DAP_001 (Default Displays) | Passed |
| 271 |  opensearch containers | ANMS_EXP_DAP_001 (Default Displays) | Passed |
| 279 |  Broken network manager report URLs | ANMS_FUN_AGT_002 (Manage Agents)<br>ANMS_FUN_BLD_002 (Generate Reports) | Passed |
| 281 |  User friendly decommutation of received reports | ANMS_EXP_DAP_004 (Received Reports)<br>ANMS_FUN_DAP_002 (Received Reports) | Passed |
| 305 |  Improve anms-core REST API Erorr Handling/Reporting | ANMS_FUN_TCC_001 (Valid Message Conversion)<br>ANMS_FUN_TCC_002 (Invalid Message Conversion)<br>ANMS_FUN_ADM_002 (Upload New, Valid ADM)<br>ANMS_FUN_ADM_003 (Upload New, Invalid ADM)<br>ANMS_FUN_ADM_004 (Valid Modifications to Existing ADM)<br>ANMS_FUN_ADM_005 (Invalid Modifications to Existing ADM) | Passed |
| 314 |  ADM Related errors in anms-core startup logs | ANMS_FUN_ADM_001 (ADM Listing) | Passed |
| 385 |  UI: Input validation for ARI builder text and CBOR fields | ANMS_EXP_BLD_001 (Navigation)<br>ANMS_FUN_BLD_002 (Generate Reports) | Passed |
| 387 |  [ANMS UI] Fix broken link to API docs page | ANMS_EXP_SYS_003 (Help Page) | Passed |



# 7. Sustaining Activities

These sustaining activities are issues identified by the label [`sustainment`](https://github.com/NASA-AMMOS/ANMS/issues?q=is%3Aissue%20milestone%3A%22ANMS%20v3.0.0%22%20label%3Asustainment) in the source repository.

Issue ID|Description|Status
--:|--|:-:
132 | Resolve anms-ui dependency deprecations | Completed
186 | Bump ION version | Completed
285 | Monitor and Merge Dependabot PRs as needed | Completed
296 | Postgres version upgrade | Completed
298 | Upgrade CodeQL actions | Completed
307 | Update third-party libraries: CAMP | Completed
308 | Update third-party libraries: ACE | Completed
309 | Update third-party libraries: Reftools | Completed
310 | Fix all Dependabot issues marked "Critical" | Completed
311 | Fix all Dependabot issues marked "High" | Completed
377 | Docker build complaint about UID 9999 greater than SYS_UID_MAX | Completed


# 8. Other

These other items are issues identified by the label [`documentation`](https://github.com/NASA-AMMOS/ANMS/issues?q=is%3Aissue%20milestone%3A%22ANMS%20v3.0.0%22%20label%3Adocumentation) in the source repository.

Issue ID|Description|Status
--:|--|:-:
206 | update docs to include instruction on displaying version in UI | Completed
254 | User Friendly Upgrade Process | Completed
286 | Update CHANGELOG | Completed
306 | Update Readme | Completed


# 9. Additional Testing

Internal integration testing of the ANMS involves a "local-to-local" deployment containing an ION manager node (for AMP transport) and several ION agent nodes (for both AMP transport and as a managed device).


# 10. Test Case Explanations

All tests passed, details on specific cases is given in the Test Plan document.


# 11. Software Status

The SLOC counts were made from a git clone using the commands:
```sh
for DIRNAME in anms-core anms-ui aricodec puppet; do \
  echo -e "\n\nDir: ${DIRNAME}"; \
  cloc ${DIRNAME} '--include-lang=Python,TypeScript,Puppet'; \
  cloc --git --diff v2.0.0 main "--match-d=${DIRNAME}/" '--include-lang=Python,TypeScript,Puppet'; \
done
```

| Component | Code Size | SLOC Added | SLOC Deleted | SLOC Changed |
| :-: | --: | --: | --: | --: |
| `anms-core` | 4524 | 764 | 974 | 270 |
| `anms-ui` | 3344 | 3344 | 0 (was not TypeScript) | 0 |
| `aricodec` | 144 | 144 | 0 (was not combined) | 0 |
| `puppet` | 1826 | 4 | 0 | 0 |

Test coverage of the whole ANMS is not captured because it operates in a federated set of containers.

Some components of the ANMS (_e.g._ ACE, CAMP, reference DM) have their own test suites and coverage metrics.

| CM Tool | CM Repository |
| -- | -- |
| Git | https://github.com/NASA-AMMOS/ANMS/ | 
| Git | https://github.com/JHUAPL-DTNMA/dtnma-ace/ |
| Git | https://github.com/JHUAPL-DTNMA/dtnma-camp/ |
| Git | https://github.com/JHUAPL-DTNMA/dtnma-tools/ |


# 12. Code Scanning and Disposition Status

Static Analysis results:

[CodeQL Analysis](https://github.com/NASA-AMMOS/ANMS/security/code-scanning): all issues closed

[Dependabot Analysis](https://github.com/NASA-AMMOS/ANMS/security/dependabot): 8 high-severity, 5 moderate, 1 low-severity

[SonarCloud Analysis](https://sonarcloud.io/project/issues?id=NASA-AMMOS_anms&impactSoftwareQualities=SECURITY&s=IMPACT_RANK&issueStatuses=OPEN%2CCONFIRMED): all Security and Blocker-severity issues closed

ANMS v3.0 - Last Scanned on 21 September 2026.

| Category | Blocker | High | Medium | Low |
| -- | --: | --: | --: | --: |
| Security Issues - To Review | 0 | 0 | 0 | 0 |
| Security Issues - Open & Confirmed | 0 | 0 | 0 | 0 |
| Security Issues - Accepted | 0 | 0 | 0 | 0 |
| Dependabot Issues | 0 | 8 | 5 | 1 |


# 13. Open Defect Summary

The [GitHub ticket list](https://github.com/NASA-AMMOS/ANMS/issues?q=is%3Aissue%20state%3Aopen%20no%3Amilestone%20label%3Abug) shows bugs that are still open and not assigned a milestone.

| Issue  ID | Description | Criticality
| --: | --- | ---
| 20 | Add support to anms-core for multiple dynamic configuration and service connection strategies | CRIT-4
| 44 | ANMS_EXP_AGT_004 (Alerts): Alert selection | CRIT-4
| 272 | ANMS_FUN_BLD_005 (Constants) – Obsolete Designation | CRIT-4
| 293 | anms-core numpy error | CRIT-4
| 399 | Warning when building images | CRIT-4

| Criticality | Count
| --- | :--
| [CRIT-1](https://github.com/NASA-AMMOS/ANMS/issues?q=is%3Aissue%20state%3Aopen%20no%3Amilestone%20label%3ACRIT-1) | 0
| [CRIT-2](https://github.com/NASA-AMMOS/ANMS/issues?q=is%3Aissue%20state%3Aopen%20no%3Amilestone%20label%3ACRIT-2) | 0
| [CRIT-3](https://github.com/NASA-AMMOS/ANMS/issues?q=is%3Aissue%20state%3Aopen%20no%3Amilestone%20label%3ACRIT-3) | 0
| [CRIT-4](https://github.com/NASA-AMMOS/ANMS/issues?q=is%3Aissue%20state%3Aopen%20no%3Amilestone%20label%3ACRIT-4) | 5


# 14. Action Item Status

| AI | Description | Status |
| -- | -- | :-: |
| _N/A_


# 15. Deviations

Deviations during this release have been documented in the [Release Plan](ANMS-v3.0-Release-Plan#deviations).