# 1. Agenda

1. Agenda
2. Review Board
3. Software Overview
4. Work Product Status (Documents)
5. Requirements
6. Improvements
7. Defect Corrections
8. Sustaining Activities
9. Other
10. Test Objectives
11. Test Environment
12. Key Test Cases
13. Test Personnel
14. Test Effort Rationale
15. Test Constraints and Risks
16. Action Item Status
17. Deviations

# 2. Review Board

|  |  | 
|--|--
| Review Board Chair | Jamie Seung Shin
| MGSS Chief Engineer | Michele Vogt
| MGSS Deputy Chief Engineer | Kyran Owen-Mankovich
| MGSS SQA Engineer | Lila Baez
| MGSS Cybersecurity Engineer | Mike Pajevski
| ASEC/ASIS SE | Ken Gieselman
| MGSS MCS AEM | Erik Monson
| MGSS System Test Lead | Madonna Ryan
| MGSS Customer Support Lead | Scott Markham
| ANMS Task Lead | Brian Sipos 
| ANMS CogE | Madeline Farina
| ANMS Test Lead | David Linko 
| Other Stakeholders | Kathy Rockwell (customer)


# 3. Software Overview

The Asynchronous Network Management System (ANMS) is a toolset to integrate a DTN Management Architecture (DTNMA) Manager with a Bundle Protocol (BP) Agent and provide user-facing tools to construct controls to remote Agents, as well as process and aggregate reports from Agents. Version 3 of ANMS is a refinement of capability and a synchronization with the latest IETF and CCSDS drafts. The v3.0 update includes an improved UI, defect fixes, usability enhancements, and sustainment updates.

Release information for the software can be found in the ANMS User or Product guides found [here](https://nasa-ammos.github.io/anms-docs/).

In terms of deviations, there are a number of open tickets in the ANMS repository that are not included in the v3.0 release plan, due to how certain tasks were out of scope for this release. Also note that as of 2024, CAMP and ACE are managed under a different Github organization and considered third-party libraries, so CAMP and ACE tickets were not included in the release plan or TRR.

# 4. Work Product Status (Documents)

In addition to the JPL-managed MGSS Controlling and Reference Documents (specifically v1.2, for SDR rev10 compliance), the following documents are being used for this release:

Document Title | DMS Doc and Revision ID | DMS Document Status
-- | -- | --
| ANMS TIP | DOC-002847 | Released 
| ANMS Release Plan | N/A | N/A
| ANMS Concept of Operations for V0.1 | DOC-005437 | Released 
| ANMS Requirements (SRD) | DOC-005083 rev B | In signature
| ANMS Architecture Design Document (ADD) | DOC-005089 | Released
| ANMS Interface Specification (SIS) | DOC-005446 | In-review 
| ANMS Test Plan | DOC-005925 | Submitted
| ANMS Test Specification | DOC-005926 | Submitted
| ANMS Test Report | Not yet started
| ANMS Release Description (RDD) | DOC-005447 rev A | In progress
| ANMS Product Guide | DOC-005444 rev B | In progress 
| ANMS User Guide | DOC-005443 rev B | In progress 
| ANMS Software Design Document (SDD) | DOC-005445 | Released

# 5. Requirements

N/A

# 6. Improvements

Specific issues with the `enhancement` label completed this release cycle:

| Ticket | Customer | Security-related | Deviation | Procedure Test(s) |
|--|--|--|--|--|
| [#1 Investigate potential scalability bottlenecks](https://github.com/NASA-AMMOS/anms/issues/1) |  | no | yes (changed from bug to enhancement) | ANMS_FUN_BLD_001 (Time-Based Rule) |
| [#145 Proxy Certificate handling cleanup for public distribution](https://github.com/NASA-AMMOS/anms/issues/145) |  | no |  | ANMS_FUN_ADM_001 (ADM Listing) |
| [#177 Consider Publishing CI-built Docker/Podman Containers to ghcr.io](https://github.com/NASA-AMMOS/anms/issues/177) |  | no |  | ANMS_FUN_BLD_001 (Time-Based Rule) |
| [#202 Add ADM Check to automated build tests](https://github.com/NASA-AMMOS/anms/issues/202) |  | no |  | ANMS_FUN_BLD_001 (Time-Based Rule) |
| [#240 ADM Upload Page should allow for multiple files](https://github.com/NASA-AMMOS/anms/issues/240) |  | no |  | ANMS_FUN_ADM_002 (Upload New, Valid ADM), ANMS_FUN_ADM_003 (Upload New, Invalid ADM)|
| [#247 Container Build Size Optimization](https://github.com/NASA-AMMOS/anms/issues/247) |  | no |  | ANMS_EXP_DAP_001 (Default Displays), ANMS_FUN_BLD_001 (Time-Based Rule) |
| [#267 Improve Version reporting and tracking](https://github.com/NASA-AMMOS/anms/issues/267) |   | no |  | ANMS_EXP_DAP_001 (Default Displays)
| [#268 UI: Help Center](https://github.com/NASA-AMMOS/anms/issues/268) |   | no |  | ANMS_EXP_SYS_003 (Help Page) |
| [#280 Updating grafana to 12.0.0](https://github.com/NASA-AMMOS/anms/issues/280) |   | no |  | ANMS_EXP_DAP_001 (Default Displays), ANMS_EXP_DAP_003 (Reports per Minutes), ANMS_EXP_DAP_004 (Received Reports), ANMS_FUN_DAP_005 (User Created Views) |
| [#282 Monitor Tab; Grafana UI Dashboard Enhancements](https://github.com/NASA-AMMOS/anms/issues/282) |   | no |  | ANMS_EXP_DAP_001 (Default Displays), ANMS_EXP_DAP_003 (Reports per Minutes), ANMS_EXP_DAP_004 (Received Reports)
| [#283 Consider switching Grafana from SQLITE to PostgreSQL and move initial config to provisioning files](https://github.com/NASA-AMMOS/anms/issues/283) |   | no |  | ANMS_EXP_DAP_001 (Default Displays), ANMS_EXP_DAP_003 (Reports per Minutes), ANMS_EXP_DAP_004 (Received Reports) |
| [#292 Core routes cleanup](https://github.com/NASA-AMMOS/anms/issues/292) |  | no |  | ANMS_FUN_BLD_001 (Time-Based Rule), ANMS_FUN_BLD_003 (Report Templates), ANMS_EXP_DAP_003 (Reports per Minutes)
| [#295 new configuration of transcoder](https://github.com/NASA-AMMOS/anms/issues/295) |  | no |  | ANMS_EXP_BLD_001 (Navigation), ANMS_FUN_BLD_001 (Time-Based Rule), ANMS_FUN_BLD_003 (Report Templates)
| [#299 Improve automated build test](https://github.com/NASA-AMMOS/anms/issues/299) |  | no |  | ANMS_EXP_DAP_001 (Default Displays)
| [#317 [ANMS-UI] Port UI from VUE to Angular](https://github.com/NASA-AMMOS/anms/issues/317) |  | no |  | ANMS_EXP_DAP_001 (Default Displays)
| [#358 [ANMS-UI] General UI usability improvements](https://github.com/NASA-AMMOS/anms/issues/358) |  | no |  | ANMS_EXP_BLD_001 (Navigation), ANMS_EXP_DAP_001 (Default Displays), ANMS_EXP_AGT_001 (Agents)

Total enhancements: 16

# 7. Defect Corrections

Specific issues with `bug` label:

| Ticket | Customer | Criticality | Security-related | Deviation | Procedure Test(s) |
|--|--|--|--|--|--|
| [#9 ANMS_EXP_AGT_001 (Agents): Date Filter](https://github.com/NASA-AMMOS/anms/issues/9) |  | CRIT-3 | no |  | ANMS_FUN_AGT_001 (Agent Information)
| [#18 ANMS_EXP_SYS_001 (User Profile): User Profile tabs](https://github.com/NASA-AMMOS/anms/issues/18) |  | CRIT-3 | no |  | ANMS_EXP_SYS_001 (User Profile)
| [#42 ANMS_EXP_AGT_004 (Alerts): Alert IDs](https://github.com/NASA-AMMOS/anms/issues/42) |  | CRIT-3 | no |  | ANMS_FUN_TCC_002 (Invalid Message Conversion), ANMS_FUN_SYS_001 (System Status) |
| [#185 anms-core failure](https://github.com/NASA-AMMOS/anms/issues/185) |  | CRIT-3 | no |  | ANMS_FUN_ADM_004 (Valid Modifications to Existing ADM), ANMS_FUN_ADM_005 (Invalid Modifications to Existing ADM) |
| [#187 Improve initial default ADM load process](https://github.com/NASA-AMMOS/anms/issues/187) |  | CRIT-3 | no |  | ANMS_FUN_ADM_001 (ADM Listing)
| [#206 update docs to include instruction on displaying version in ](https://github.com/NASA-AMMOS/anms/issues/206) |  | CRIT-4 | no |  | ANMS_EXP_DAP_001 (Default Displays), ANMS_EXP_SYS_003 (Help Page) |
| [#220 dtnma-tools agent and manager SchedulerRunner segfault](https://github.com/NASA-AMMOS/anms/issues/220) |  | CRIT-3 | no |  | ANMS_FUN_BLD_002 (Generate Reports), ANMS_FUN_AGT_001 (Agent Information) |
| [#237 Status window for UI actions](https://github.com/NASA-AMMOS/anms/issues/237) |  | CRIT-3 | no |  | ANMS_FUN_ADM_005 (Invalid Modifications to Existing ADM), ANMS_EXP_BLD_001 (Navigation), ANMS_FUN_AGT_002 (Manage Agents)
| [#245 Submit in build tab does not refresh table](https://github.com/NASA-AMMOS/anms/issues/245) |  | CRIT-4 | no |  | ANMS_EXP_BLD_001 (Navigation)
| [#246 JS dependencies (Node, Vue, etc.)](https://github.com/NASA-AMMOS/anms/issues/246) |  | CRIT-3 | yes |  | ANMS_EXP_DAP_001 (Default Displays)
| [#253 UI has uncaught exception on failure to retrieve Agents listing](https://github.com/NASA-AMMOS/anms/issues/253) |  | CRIT-4 | no |  | ANMS_FUN_AGT_002 (Manage Agents)
| [#255 ARI Transcoding Performance](https://github.com/NASA-AMMOS/anms/issues/255) |  | CRIT-3 | no |  | ANMS_EXP_BLD_001 (Navigation), ANMS_FUN_BLD_002 (Generate Reports) |
| [#266 UI: Builder should better filter ARI dropdowns](https://github.com/NASA-AMMOS/anms/issues/266) |  | CRIT-3 | no |  | ANMS_EXP_BLD_001 (Navigation), ANMS_FUN_BLD_002 (Generate Reports)
| [#270 Caching sometimes causes build failures](https://github.com/NASA-AMMOS/anms/issues/270) |  | CRIT-4 | no |  | ANMS_EXP_DAP_001 (Default Displays)
| [#271 opensearch containers](https://github.com/NASA-AMMOS/anms/issues/271) |  | CRIT-3 | no |  | ANMS_EXP_DAP_001 (Default Displays)
| [#279 Broken network manager report URLs](https://github.com/NASA-AMMOS/anms/issues/279) |  | CRIT-4 | no |  | ANMS_FUN_AGT_002 (Manage Agents), ANMS_FUN_BLD_002 (Generate Reports) |
| [#281 User friendly decommutation of received reports](https://github.com/NASA-AMMOS/anms/issues/281) |  | CRIT-3 | no | yes (changed from enhancement to bug) | ANMS_EXP_DAP_004 (Received Reports), ANMS_FUN_DAP_002 (Received Reports) |
| [#305 Improve anms-core REST API Error Handling/Reporting](https://github.com/NASA-AMMOS/anms/issues/305) |  | CRIT-3 | no |  | ANMS_FUN_TCC_001 (Valid Message Conversion), ANMS_FUN_TCC_002 (Invalid Message Conversion), ANMS_FUN_ADM_002 (Upload New, Valid ADM), ANMS_FUN_ADM_003 (Upload New, Invalid ADM), ANMS_FUN_ADM_004 (Valid Modifications to Existing ADM), ANMS_FUN_ADM_005 (Invalid Modifications to Existing ADM) |
| [#314 ADM Related errors in anms-core startup logs](https://github.com/NASA-AMMOS/anms/issues/314) |  | CRIT-4 | no |  | ANMS_FUN_ADM_001 (ADM Listing)
| [#385 UI: Input validation for ARI builder text and CBOR fields](https://github.com/NASA-AMMOS/anms/issues/385) |  | CRIT-3 | no |  | ANMS_EXP_BLD_001 (Navigation), ANMS_FUN_BLD_002 (Generate Reports)
| [#387 [ANMS UI] Fix broken link to API docs page](https://github.com/NASA-AMMOS/anms/issues/387) |  | CRIT-4 | no |  | ANMS_EXP_SYS_003 (Help Page)

Total defects: 21

| Defect Criticality | Correct Defect Count
|--|--
| CRIT-1 | 0
| CRIT-2 | 0
| CRIT-3 | 14 
| CRIT-4 | 7 

# 8. Sustaining Activities

Specific issues with `sustainment` label:

| Ticket | Customer | Security-related | Deviation | Procedure Test(s) |
|--|--|--|--|--|
| [#132 Resolve anms-ui dependency deprecations](https://github.com/NASA-AMMOS/anms/issues/132) |   | no |  | ANMS_EXP_DAP_001 (Default Displays), ANMS_FUN_DPT_003 (Run Github CI/CD) |
| [#186 Bump ION version](https://github.com/NASA-AMMOS/anms/issues/186) |   | no |  | ANMS_FUN_BLD_001 (Time-Based Rule)
| [#285 Monitor and merge Dependabot PRs as needed](https://github.com/NASA-AMMOS/anms/issues/285) |   | yes |  | ANMS_FUN_DPT_003 (Run Github CI/CD)
| [#296 Postgres version upgrade](https://github.com/NASA-AMMOS/anms/issues/296) |   | no |  | ANMS_EXP_DAP_005 (ARIs), ANMS_FUN_ADM_001 (ADM Listing)
| [#298 Upgrade CodeQL actions](https://github.com/NASA-AMMOS/anms/issues/298) |   | no |  | ANMS_FUN_DPT_003 (Run Github CI/CD)
| [#307 Update third-party libraries: CAMP](../issues/307)|  | no | | ANMS_FUN_BLD_001 (Time-Based Rule), ANMS_FUN_BLD_010 (State-Based Rule)
| [#308 Update third-party libraries: ACE](../issues/308)|  | no | | ANMS_FUN_BLD_001 (Time-Based Rule), ANMS_FUN_BLD_010 (State-Based Rule)
| [#309 Update third-party libraries: Reftools](../issues/309)|  | no | | ANMS_FUN_BLD_001 (Time-Based Rule), ANMS_FUN_BLD_010 (State-Based Rule)
| [#310 Fix all Dependabot issues marked "Critical"](../issues/310)|  | yes | | ANMS_FUN_BLD_001 (Time-Based Rule), ANMS_FUN_BLD_002 (Generate Reports), ANMS_FUN_DPT_003 (Run Github CI/CD) |
| [#311 Fix all Dependabot issues marked "High"](../issues/311)|  | yes | | ANMS_FUN_BLD_001 (Time-Based Rule), ANMS_FUN_BLD_002 (Generate Reports), ANMS_FUN_DPT_003 (Run Github CI/CD)
| [#377 Docker build complaint about UID 9999 greater than SYS_UID_MAX](https://github.com/NASA-AMMOS/anms/issues/377) |  | no | yes (not in revised RP) | ANMS_FUN_DPT_001(deploy with Docker), ANMS_FUN_DPT_002(deploy with Podman) |

Total number of sustaining activities: 11 

We are verifying the sustaining activities via regression testing (e.g. CI jobs to verify any branch or commit, and then actual regression testing done by our tester) and inspection (verified by our tester).

# 9. Other

Specific issues with `documentation` label:

| Ticket | Customer | Security-related | Deviation | 
|--|--|--|--|
| [#254 User Friendly Upgrade Process](https://github.com/NASA-AMMOS/anms/issues/254) |  | no | yes (changed from enhancement to documentation) | 
| [#286 Update Changelog](https://github.com/NASA-AMMOS/anms/issues/286) |  | no |  |  
| [#306 Update Readme](https://github.com/NASA-AMMOS/anms/issues/306) |  | no |  |  

Total number of documentation issues: 3

# 10. Test Objectives

The objective of these tests is to verify the fixes, enhancements, and sustainment updates identified in the release plan, as well as finding usability issues. Overall capability has changed since version 2.0. 

# 11. Test Environment

* The ANMS proper runs on an RHEL 9 host within Podman (v5.2) containers
* Each container is based on the RedHat UBI 9 image
* All external authentication, authorization, and auditing (AAA) is provided by a CAM Gateway on the same host
* The local test environment uses an emulated CAM Gateway for isolation from external resources
* When installed with a CAM Gateway, the ANMS relies on the related CAM and user directory to operate properly
* Surrogate Agents and the Manager transport proxy for testing are provided by containers on the same host – the transport proxy and agents operate on an isolated test IP network
* The ADMs chosen for test are pre-existing and network-oriented
* A mission specific set of ADMs would be exercised as part of a more focused mission-integration test case
* Third-party libraries like CAMP and ACE are used by ANMS as well 

# 12. Key Test Cases

Each of the major functional areas is described with a representative test case as follows: 

### Test Case 1: ANMS_FUN_ADM_001
Description: ADM Listing
Requirements/Improvements verified:
* SRD-1977 (4.4.3) - The DAC shall allow for the query of data and the return of that data via interfaces
* SRD-2017 (4.6.2.3) - The ACT shall allow users to remove AMA mutable definitions from AMA Agents to and through the ANMS
* NOTE: The ACT will warn users if they are removing AMA Agent definitions from the local ANMS which are still known to be located on AMA Agents managed over an Agent Network

### Test Case 2: ANMS_FUN_AGT_002
Description: Manage Agents
Requirements/Improvements verified:
* SRD-1963 (4.3.5) - The CPC shall validate all data and control flows that it orchestrates through the ANMS
* SRD-1967 (4.3.5.4) -The CPC shall perform basic validation of commands from Agent Communications interfaces intended for delivery to AMA Agents
* SRD-1988 (4.5.2) -The AAC shall provide gateway interfaces for user applications on a UserNetwork to command AMA Agents
* SRD-2014 (4.6.2) The ANMS shall provide an AMA Agent Console (ACT) used for constructing and sending AMA controls to AMA Agents via the ANMS
* SRD-2016 (4.6.2.2) - The ACT shall allow users to send AMA mutable object definitions to AMA Agents to and through the ANMS

### Test Case 3: ANMS_FUN_BLD_002
Description: Generate Reports
Requirements/Improvements verified:
* SRD-1945 (4.3.1.2) - The CPC shall persistently store all AMA messages using Data Access interfaces
* SRD-1946 (4.3.1.3) - The CPC shall pass AMA messages to the TCC using AMA Packaging Interfaces
* SRD-2019 (4.6.2.5) - The ACT shall display available objects to the user to assist in the creation of AMA mutable objects and control execution

### Test Case 4: ANMS_FUN_DAP_002
Description: Received Reports
Requirements/Improvements verified:
* SRD-1956 (4.3.3.2) - The CPC shall track data processed to the extent necessary to determine the status of loaded automation controls
* SRD-1969 (4.4.1) - The DAC shall transcode and otherwise alter the representation of data to aid in the efficiency of data storage and retrieval
* SRD-1971 (4.4.2) -The DAC shall persist data for long-term storage in a way that can be retrieved by the on-line system
* SRD-1972 (4.4.2.1) - The DAC shall maintain records of all historical messages and events within the ANMS system
* SRD-2000 (4.6.1.3) -The DVA shall display network health statistics

### Test Case 5: ANMS_EXP_SYS_001
Description: User Profile
Requirements/Improvements verified:
* SRD-2006 (4.6.3.2) - The ADC shall provide mechanisms to create, update, and remove users from the ANMS. 
* SRD-2007 (4.6.3.3) - The ADC shall provide mechanisms to create, update, and remove user roles and groups from the ANMS. 
* SRD-2008 (4.6.3.4) - The ADC shall maintain the mapping of users to user roles and groups. 


### Test Case 6: ANMS_FUN_TCC_001
Description: Valid Message Conversion
Requirements/Improvements verified:
* SRD-1930 (4.2.1) - The TCC shall convert AMA objects from one supported AMA format to another through the use of codecs
* SRD-1931 (4.2.1.1) - The TCC shall provide functions and codecs for the translation to/from defined AMA object formats
* SRD-1940 (4.2.4) - The TCC shall store information needed to properly transcode and verify AMA objects

# 13. Test Personnel

| Person | Role | Assignment(s) | Availability (hours)
|--|--|--|--
| David Linko | Test Lead | Execute test procedures | 100
| David Edell | Support | Supports SW components | 20
| Brian Sipos | Support | Supports SW deployment | 20

Total hours: 140

# 14. Test Effort Rationale

When used with a CAM Emulator and local surrogate Agents, there are no external dependencies associated with testing. The test effort schedule for formal testing is 9/4/2026 through 10/6/2026, and the total test execution time is summed from the individual test case estimates in the ANMS Test Plan. Test personnel are shared among a few other active projects. 

# 15. Test Constraint And Risks

If testing with a CAM Server is desired, then more coordination with the test environment is needed because the CAM Gateway must run with an associated CAM Server. Likewise, if testing with external Agents is desired then coordination with hosts/owners of those Agents is needed because the Agent—Manager association requires some manual configuration.

# 16. Action Item Status

None.

# 17. Deviations

This section lists any deviations comparing this TRR presentation to the *revised* ANMS v3.0 Release Plan (revised in June 2026). Any deviations between the revised RP and the original RP are described in the deviations section of the that RP and are not mentioned here; however, as a reminder, any RLIs descoped from the original RP impacted customer needs/requests and were simply descoped due to being unnecessary for this release. 

The following table lists any RLIs that are either mentioned in this presentation but aren't found in the revised RP, or *are* in the revised RP but were changed in some way. This means they were tickets completed or altered after the final submission and approval of the revised RP. These RLIs are also listed in the tables of sections 6, 7, and 8 and are noted as such in the "Deviation" column.

| Ticket | Type | Security-related | Notes
|--|--|--|--|
| [#1 Investigate potential scalability bottlenecks](https://github.com/NASA-AMMOS/anms/issues/1) | enhancement | no | no | changed from bug to enhancement | 
| [#254 User Friendly Upgrade Process](https://github.com/NASA-AMMOS/anms/issues/254) | documentation | no | changed from enhancement to documentation |
| [#281 User friendly decommutation of received reports](https://github.com/NASA-AMMOS/anms/issues/281) | bug (CRIT-3) | no | changed from enhancement to bug |
| [#282 Monitor Tab; Grafana UI Dashboard Enhancements](https://github.com/NASA-AMMOS/anms/issues/282) | documentation | no | changed from enhancement to documentation  |
| [#377 Docker build complaint about UID 9999 greater than SYS_UID_MAX](https://github.com/NASA-AMMOS/anms/issues/377) |  sustainment | no | not in revised RP | 
| [#385 UI: Input validation for ARI builder text and CBOR fields](https://github.com/NASA-AMMOS/anms/issues/385) |  | CRIT-3 | no |  | ANMS_EXP_BLD_001 (Navigation), ANMS_FUN_BLD_002 (Generate Reports)
| [#387 [ANMS UI] Fix broken link to API docs page](https://github.com/NASA-AMMOS/anms/issues/387) |  | CRIT-4 | no |  | ANMS_EXP_SYS_003 (Help Page)

Total: 7

All work outlined in the revised RP was completed this release cycle, meaning there are no RLI deviations of that nature.

