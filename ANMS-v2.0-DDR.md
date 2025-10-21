# 1. Agenda

1. Agenda
1. Review Board
1. Software Overview
1. Work Product Status
1. Requirements
1. List of Software Change 
1. Test Status Summary
1. Test Case Explanation(s)
1. Unverified Requirements
1. Unverified Improvements
1. Unverified Defect Corrections
1. Software Status
1. Open Defect Summary
1. Open CRIT 1 & 2 Defects
1. Action Item Status
1. Deviation Summary
1. Deviations

# 2. Review Board
|  |  | 
|--|--
| Review Board Chair | Jamie Shin
| MGSS Chief Engineer | Michele Vogt
| ANMS Task Lead |David Linko (for Brian Sipos)
| ANMS CogE | Madeline Farina
| MGSS Software Quality Assurance Engineer | N/A
| MGSS MCS AEM | Erik Monson
| MGSS System Test Lead | Madonna Ryan
| MGSS Cybersecurity Engineer | Mike Pajevski
| MGSS Customer Support Lead | Scott Markham
| Customer | Kathy Rockwell

# 3. Software Overview 

## Terms

Protocols:
* The Asynchronous Management Protocol (AMP) allows managing remote devices over delayed or disrupted transports
* The Bundle Protocol (BP) is a datagram (self-contained) transport layer which can operate over delayed or disrupted links and paths with arbitrary hop-lengths
* A Convergence Layer (CL) is how BP bundles are transported over a single hop of an end-to-end path
* The Internet Protocol (IP) is for terrestrial/wide-area internetworking

Terms:
* An Application Data Model (ADM) defines fixed structural objects, similar to a YANG or SMI model
* Runtime managed objects are part of the Operational Data Model (ODM)
* Both ADM and ODM objects have a Uniform Resource Identifier (URI) form of naming which is called its Asynchronous Resource Identifier (ARI), similar in function to an SMI Object Identifier (OID) but with parameters


## System

* The Asynchronous Network Management System (ANMS) is a toolset to integrate a DTN Management Architecture (DTNMA) Manager with a Bundle Protocol (BP) Agent and provide user-facing tools to construct controls to remote Agents, as well as process and aggregate reports from Agents
* Requirements were removed and in terms of capability, the tools ANMS v2.0 uses (ACE, CAMP) were updated via the latest IETF drafts
* The scope of the ANMS is on the Manager side
* The test configuration contains a pre-existing set of ADMs related to agent management
* The test environment contains several Agents with pre-planned states

Version 2 of ANMS is a refinement of capability and a synchronization with the latest IETF and CCSDS drafts. This release removes JPL ION as a direct deployment dependency. Because of this, the ANMS does not configure or depend upon BP security or any particular convergence layers. This removes the need to configure ION or any other BPA for the developer. The v2.0 update includes defect fixes, usability enhancements, and sustainment updates.

## Parts
* The logical diagram found in the ANMS Product guide found [here](https://nasa-ammos.github.io/anms-docs/product-guide/manual.pdf) includes 5 primary types of host 
* The User Agent and Managed Device can have any number of instances (simultaneous use is resource-limited but in the thousands for modest resources)

 ![alt](https://nasa-ammos.github.io/anms-docs/product-guide/html/anms-components-protocol.svg)


# 4. Work Product Status

In addition to the JPL-managed [MGSS Controlling and Reference Documents](https://wiki.jpl.nasa.gov/display/MGSS/MGSS+Controlling+and+Reference+Documents) (specifically v1.2, for SDR rev10 compliance), the following documents are being used for this release:

Document Title | DMS Doc and Revision ID | DMS Document Status
-- | -- | --
| ANMS TIP | DOC-002847 | Released 
| ANMS Release Plan | N/A | N/A
| ANMS Concept of Operations for V0.1 | DOC-005437 | Released 
| ANMS Requirements (SRD) | DOC-005083 rev B | In signature
| ANMS Architecture Design Document (ADD) | DOC-005089 | Released
| ANMS Interface Specification (SIS) | DOC-005446 rev B | In-review 
| ANMS Test Plan | DOC-005925 | In-review
| ANMS Test Specification | DOC-005926 | In-review
| ANMS Test Report for v1.1 | DOC-005442 | In progress
| ANMS Release Description (RDD) | DOC-005447 rev A | In progress
| ANMS Product Guide | DOC-005444 rev B | In progress 
| ANMS User Guide | DOC-005443 rev B | In progress 
| ANMS Software Design Document (SDD) | DOC-005445 | Released


# 5. Requirements

We removed the following untestable requirements, once listed (and now removed) from the Software Requirements Document rev B:

	•	4.2.1.2
	•	4.2.4.1
	•	4.3.2.1
	•	4.3.2.3
	•	4.4.2.4
	•	4.5.1.2
	•	4.5.2.2
	•	4.5.3
	•	4.6.3.5

Total: 9

There are no new requirements.

# 6. List of Software Changes 

Data collected on 10/14/2025

## Improvements

Specific issues with `enhancement` label:

| Ticket | Security-related | Deviation? |
|--|--|--|
| [#10 Received Reports: Header Row](../issues/10) | no | yes |
| [#14 Message Groups: Information Option](../issues/14) | no | yes |
| [#25: Navigation: ARI Submission](../issues/25) | no | yes |
| [#38 EDDs: ARI selection on Build tab](../issues/38) | no | unchanged from v1.2 RP |
| [#77 Upload New, Valid ADM](../issues/77) | no | unchanged from v1.2 RP |
| [#100 Manage Agents](../issues/100) | no | yes |
| [#106 Time-Based Rule: Control creation](../issues/106) | no | unchanged from v1.2 RP |
| [#113 Generate Reports - Report displays](../issues/113) | no | yes |
| [#134 Podman compatibility with ANMS](../issues/134) | no | unchanged from v1.2 RP |
| [#141 Support for standardized building of containers](../issues/141) | no | unchanged from v1.2 RP |
| [#142 Network ports in docker compose file](../issues/142) | no | unchanged from v1.2 RP |
| [#143 Remove usage of docker.sock in anms-core image](../issues/143) | no | unchanged from v1.2 RP |
| [#146 Podman: review usage of privileged and cap_add flags](../issues/146) | no | unchanged from v1.2 RP |
| [#152 Make ANMS functions accessible through backend API](../issues/152) | no | unchanged from v1.2 RP |
| [#167 Remove ION dependency](../issues/167) | no | added to v2.0 RP |
| [#168 Consolidate core route to translate and send command](../issues/168) | no | added to v2.0 RP |
| [#169 Provide a "light" deployment](../issues/169) | no | added to v2.0 RP |
| [#171 Provide a direct-LDAP access control gateway](../issues/171) | no | added to v2.0 RP |
| [#176 Eliminate nginx container](../issues/176) | no | added to v2.0 RP |

Note that "new" implies a RLI that was completed but not in either release plan (RP).

Total number of new improvements: 19

## Defect Repairs

Specific issues with `bug` label:

| Ticket | Criticality | Deviation? |
|--|--|--|
| [#12 Valid Message Conversion: Transcoder log display](../issues/12) | CRIT-4 | yes |
| [#13 Valid Message Conversion: Pending](../issues/13) | CRIT-4 | yes |
| [#16 Manage Agents: Invalid TBR entries](../issues/16) | CRIT-4 | yes |
| [#17 Received Reports: Report Title](../issues/17) | CRIT-4 | yes |
| [#27 Navigation: Page refresh](../issues/27) | CRIT-4 | yes |
| [#31 ADM Listing: Missing controls](../issues/31) | CRIT-4 | yes |
| [#39 EDDs: EDDs with REF](../issues/39) | CRIT-4 | unchanged from v1.2 RP |
| [#46 Generate Reports: Source report input](../issues/46) | CRIT-4 | yes |
| [#47 Upload New, Valid ADM: Missing operation](../issues/47) | CRIT-4 | yes |
| [#50 Known package issues](../issues/50) | CRIT-4 | yes |
| [#87 Invalid Modifications to Existing ADM: Original ADM removed](../issues/87) | CRIT-4 | yes |
| [#91 Received Reports – Report displays](../issues/91) | CRIT-4 | yes |
| [#97 Time-Based Rule](../issues/97) | CRIT-3 | yes |
| [#98 Generate Reports – ADM table](../issues/98) | CRIT-4 | yes |
| [#104 Agent Information – Agent address](../issues/104) | CRIT-4 | yes |
| [#110 Generate Reports – Setup](../issues/110) | CRIT-3 | yes |
| [#112 Generate Reports – BP full report](../issues/112) | CRIT-4 | unchanged from v1.2 RP |
| [#114 Report Templates](../issues/114) | CRIT-3 | yes |
| [#121 No table generation](../issues/121) | CRIT-3 | unchanged from v1.2 RP |
| [#140 Investigate purpose of Docker socket API](../issues/140) | CRIT-3 | unchanged from v1.2 RP |
| [#164 CI deploy issue](../issues/164) | CRIT-4 | yes |
| [#174 Updating ANMS-CORE Routes to use new SQL schema](../issues/174) | CRIT-4 | yes |
| [#215 Transcoder log table navigation misbehaviour](../issues/215) | CRIT-3 | yes |
| [#216 Same correlator nonce misbehaviour](../issues/216) | CRIT-3 | yes |
| [#224 Build for Podman and Docker broken on main](../issues/224) | CRIT-3 | yes |
| [#235 Uploading new YANG file is broken](../issues/235) | CRIT-4 | yes |
| [#239 Invalid use of “ari:” text prefix for binary form of values](../issues/239) | CRIT-4 | yes |
| [#250 Amp-manager socker errno 111](../issues/250) | CRIT-4 | yes |
| [#252 Deleting an ADM](../issues/252) | CRIT-3 | yes |

Total number of defect repairs: 29

| Defect Criticality | Defect Count
|--|--
| CRIT-1 | 0
| CRIT-2 | 0
| CRIT-3 | 9 
| CRIT-4 | 20 

## Sustaining Activities 

Specific issues with `sustainment` label:

| Ticket | Security-related | Deviation? |
|--|--|--|
| [#103 Clean up SQL scripts under amp-sql](../issues/103) | no | unchanged from v1.2 RP |
| [#125 Fix docker image build warnings](../issues/125) | no | unchanged from v1.2 RP |
| [#126 Allow release building without starting containers](../issues/126) | no | unchanged from v1.2 RP |
| [#133 Ongoing resolution of Dependabot security issues](../issues/133) | no | yes |
| [#136 Fix all Dependabot issues marked "Critical"](../issues/136) | yes | unchanged from v1.2 RP |
| [#137 Fix all Dependabot issues marked "High"](../issues/137) | yes | unchanged from v1.2 RP |
| [#138 Fix all Dependabot issues marked "Moderate" Set 1](../issues/138) | yes | unchanged from v1.2 RP |
| [#139 Fix all Dependabot issues marked "Moderate" Set 2](../issues/139) | yes | unchanged from v1.2 RP |
| [#147 Update third-party libraries](../issues/147) | no | unchanged from v1.2 RP |
| [#148 Migrate CAMP repo](../issues/148) | no | unchanged from v1.2 RP |
| [#149 Migrate ACE repo](../issues/149) | no | unchanged from v1.2 RP |
| [#173 Updating ANMS-CORE Models to use new SQL schema](../issues/173) | no | yes |
| [#175 update granfana to use new database](../issues/175) | no | yes |
| [#207 SonarQube scan setup](../issues/207) | yes | yes |
| [#213 Remove dead code to resolve SonarQube security issues](../issues/213) | yes | yes |
| [#214 Remove code and use AMP Manager directly to resolve SonarQube security issues](../issues/214) | yes | yes |
| [#219 Move healthcheck role back into ANMS source](../issues/219) | no | yes |
| [#222 The amp-manager container does not need systemd](../issues/222) | no | yes |
| [#225 Make sure no write permissions are assigned to the copied resource (SonarQube)](../issues/225) | yes | yes |
| [#226 Resolve copying recursively issue (SonarQube)](../issues/226) | yes | yes |
| [#227 Investigate enforcing HTTPS (SonarQube)](../issues/227) | yes | yes |
| [#228 Add "--ignore-scripts" argument (SonarQube)](../issues/228) | yes | yes |
| [#248 updating to latest dtnma-tools](../issues/248) | no | yes |

Total number of sustaining activities: 23

# 7. Test Status Summary

| Metric | Count
|--|--
| Total Number of Tests | 35
| Passed | 23
| Passed with Comments | 9
| Passed with Known Issues | 1
| Partial pass | 2
| Deferred | 0
| Not executed | 0
| Failed | 0

# 8. Test Case Explanation(s)

### Test Case 1: ANMS_FUN_DAP_002 
* Description: Received Reports
* Result: Passed with Comments
* Reason: Test case executed as specified in the test specification. It would be useful to be able to see the entire 'report-list' column in the Received Reports panel.  It is awkward to scroll through the field to review its contents.  Adding an option to hover over the entire field  or to export the selection would help. 

### Test Case 2: ANMS_EXP_DAP_005 
* Description: ARIs
* Result: Passed with Known Issue
* Reason: Test case executed as specified in the test specification,  with known issue for missing panel information icon, previously submitted.

### Test Case 3: ANMS_FUN_BLD_006 
* Description: Variables
* Result: Partial
* Reason: Variables were successfully generated and used in reports, but results were not obtained when submitted to an agent.  It is the responsibility of the agent to evaluate the expression, making this issue out of the purview of ANMS.

### Test Case 3: ANMS_FUN_BLD_009 
* Description: Multiple Controls
* Result: Partial
* Reason: Expected resullts for TBRs with multiple controls sent to two agents did not consistently produce the expected results.

# 9. Unverified Requirements

There are none. Note that "unverified" means our tester could not come up with a procedure for them. 

| Requirement ID | Requirement Stagement | Rational for Not Verifying Requirement
|--|--|--
| n/a | n/a | n/a

# 10. Unverified Improvements 

There are none.

# 11. Unverified Defect Corrections 

There are none.


# 12. Software Status


| Component | Lines of Code | Lines added | Total Lines | Comment Lines | Code Coverage
|--|--|--|--|--|--
| ANMS | 10.3k | 1.6k | 47.5k | 2.9k | TBD

Code Cover is TBD because we do not have an built-in mechanism to collect code coverage from ANMS as a deployed system.

* CM Tool: Github, CM Repository: https://github.com/NASA-AMMOS/anms

* Package: ICA for v2.0 release is ICA-48271: https://jira.jpl.nasa.gov/browse/ICA-48271

# 13. Open Defect Summary

| Metric | Prior DDR (v1.1) | This DDR (v2.0)
|--|--|--
| Defects Opened in Cycle | 20 | 15
| Defects Closed in Cycle | 12 | 25
| Open Criticality 1 Defects | 0 | 0
| Open Criticality 2 Defects | 0 | 0 
| Open Criticality 3 Defects | 1 | 2
| Open Criticality 4 Defects | 26 | 13
| Open Unassigned Criticality Defects | 0 | 0

Note that Defects opened in cycle does not equal all Open defects because some defects pre-existed this cycle. 


# 14. Open CRIT 1 & 2 Defects

This release has no CRIT-1 or 2 defects.

# 15. Action Item Status 

* Action Item MGSSAITS-1819 : opened at the v1.1 DDR (now closed) 

# 16. Deviation Summary

| Deviation Category | Planned | Realized | Added
|--|--|--|--
| Requirements | 0 | 0 | 0 |
| Improvements | 14 | 19 | 5 |
| Defect Repairs | 4 | 29 | 25 |
| Sustaining Activities | 10 | 23 | 13 |


# 17. Deviations 

The only deviations to note are that the following RLIs were added after finalization and approval of the v2.0 Release Plan:

| Ticket | Security Related | Category
|--|--|--
| [#10 Received Reports: Header Row](../issues/10) | no | Improvement
| [#14 Message Groups: Information Option](../issues/14) | no | Improvement
| [#25: Navigation: ARI Submission](../issues/25) | no | Improvement
| [#100 Manage Agents](../issues/100) | no | Improvement
| [#113 Generate Reports - Report displays](../issues/113) | no | Improvement
| [#12 Valid Message Conversion: Transcoder log display](../issues/12) | no | Defect
| [#13 Valid Message Conversion: Pending](../issues/13) | no | Defect
| [#16 Manage Agents: Invalid TBR entries](../issues/16) | no | Defect
| [#17 Received Reports: Report Title](../issues/17) | no | Defect
| [#27 Navigation: Page refresh](../issues/27) | no | Defect
| [#31 ADM Listing: Missing controls](../issues/31) | no | Defect
| [#46 Generate Reports: Source report input](../issues/46) | no | Defect
| [#47 Upload New, Valid ADM: Missing operation](../issues/47) | no | Defect
| [#50 Known package issues](../issues/50) | no | Defect
| [#87 Invalid Modifications to Existing ADM: Original ADM removed](../issues/87) | no | Defect
| [#91 Received Reports – Report displays](../issues/91) | no | Defect
| [#97 Time-Based Rule](../issues/97) | no | Defect
| [#98 Generate Reports – ADM table](../issues/98) | no | Defect
| [#104 Agent Information – Agent address](../issues/104) | no | Defect
| [#110 Generate Reports – Setup](../issues/110) | no | Defect
| [#114 Report Templates](../issues/114) | no | Defect
| [#164 CI deploy issue](../issues/164) | no | Defect
| [#174 Updating ANMS-CORE Routes to use new SQL schema](../issues/174) | no | Defect
| [#215 Transcoder log table navigation misbehaviour](../issues/215) | no | Defect
| [#216 Same correlator nonce misbehaviour](../issues/216) | no | Defect
| [#224 Build for Podman and Docker broken on main](../issues/224) | no | Defect
| [#235 Uploading new YANG file is broken](../issues/235) | no | Defect
| [#239 Invalid use of “ari:” text prefix for binary form of values](../issues/239) | no | Defect
| [#250 Amp-manager socker errno 111](../issues/250) | no | Defect
| [#252 Deleting an ADM](../issues/252) | no | Defect
| [#133 Ongoing resolution of Dependabot security issues](../issues/133) | no | Sustainment
| [#173 Updating ANMS-CORE Models to use new SQL schema](../issues/173) | no | Sustainment
| [#175 update granfana to use new database](../issues/175) | no | Sustainment
| [#207 SonarQube scan setup](../issues/207) | yes | Sustainment
| [#213 Remove dead code to resolve SonarQube security issues](../issues/213) | yes | Sustainment
| [#214 Remove code and use AMP Manager directly to resolve SonarQube security issues](../issues/214) | yes | Sustainment
| [#219 Move healthcheck role back into ANMS source](../issues/219) | no | Sustainment
| [#222 The amp-manager container does not need systemd](../issues/222) | no | Sustainment
| [#225 Make sure no write permissions are assigned to the copied resource (SonarQube)](../issues/225) | yes | Sustainment
| [#226 Resolve copying recursively issue (SonarQube)](../issues/226) | yes | Sustainment
| [#227 Investigate enforcing HTTPS (SonarQube)](../issues/227) | yes | Sustainment
| [#228 Add "--ignore-scripts" argument (SonarQube)](../issues/228) | yes | Sustainment
| [#248 updating to latest dtnma-tools](../issues/248) | no | Sustainment


In other words, there are more tickets closed at DDR than what is in the v2.0 release plan. This is due to ongoing efforts to integrate ANMS v2.0 with internal software and/or projects (using internal funding). 

