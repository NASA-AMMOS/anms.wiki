The associated repository milestones are [ANMS v3.0.0](../milestone/3), [ACE v2.2.0](https://github.com/JHUAPL-DTNMA/dtnma-ace/milestone/4),
and [CAMP v3.2.0](https://github.com/JHUAPL-DTNMA/dtnma-camp/milestone/4). Note that the ACE and CAMP repositories have transitioned to be under the JHUAPL-DTNMA organization instead of NASA-AMMOS; therefore, their tickets fall outside of the scope of this release plan. 

# Identification of Products

| AMMOS Configuration ID | Program Set Name | Program Set Version Number
|--|--|--
| 631.17 | Asynchronous Network Management System (ANMS) | 3.0

# Release Overview

This release includes the following categories of changes:

* CRIT-2, CRIT-3, and CRIT-4 bug fixes from issues identified in ANMS v2.0 testing and from user input
* Updates to third-party libraries (security and otherwise)
* UI and backend enhancements to improve usability 

# Release Customers

This will affect users from the DSN exercising ANMS for their DTN roll-out.

# Controlling Documents

In addition to the JPL-managed [MGSS Controlling and Reference Documents](https://wiki.jpl.nasa.gov/display/MGSS/MGSS+Controlling+and+Reference+Documents), the following documents are being used for this release:

| Title | Document Number
|--|--
| Management Plan | DOC-000175 rev A
| Task Implementation Plan | DOC-002847
| MGSS Implementation and Maintenance Task Requirements | DOC-001455 rev I
| MGSS Controlling and Reference Document | version 1.2

# Process Deviations

None.

# Delivery Risks

None. 

# Dependencies 

Certain RLIs are dependent on third party software:

* [#246 JS dependencies (Node, Vue, etc.)](../issues/246)
* [#186 Bump ION version](../issues/186)
* [#307 Update third-party libraries: CAMP](../issues/307)
* [#308 Update third-party libraries: ACE](../issues/308)
* [#309 Update third-party libraries: Reftools](../issues/309)

Additionally, the following RLIs were generated due to updates of third-party libraries leading to potential security concerns:

* [#285 Monitor and Merge Dependabot PRs as needed](../issues/285)
* [#310 Fix all Dependabot issues marked "Critical"](../issues/310)
* [#311 Fix all Dependabot issues marked "High"](../issues/311)

# Release Activities

| Milestone | Scheduled Date
|--|--
| Test Readiness Review | 03 September 2026
| Delivery and Deployment Review | 15 October 2026

# Current Release Line Items

## Requirements

No specific issues.

## Improvements

Specific issues with `enhancement` label:

| Ticket | Customer | Security-related |
|--|--|--|
| [#3 ANMS_FUN_BLD_001 (Time-Based Rule): Edit string](../issues/3) |  | no |
| [#145 Proxy Certificate handling cleanup for public distribution](../issues/145) |  | no |
| [#156 Migrate anms-ui build tools from vue-cli to Vite](../issues/156) |  | no |
| [#202 Add ADM Check to automated build tests](../issues/202) |  | no |
| [#238 Horizontal scroll bar for build tab history](../issues/238) |  | no |
| [#240 ADM Upload Page should allow for multiple files](../issues/240) |  | no |
| [#247 Container Build Size Optimization](../issues/247) |  | no |
| [#254 User Friendly Upgrade Process](../issues/254) |  | no |
| [#261 Log outgoing ADMs](../issues/261) |  | no |
| [#263 UI: Navigation Tabs should allow opening in new window/tab](../issues/263) |  | no |
| [#264 UI: Make resending ARIs from Build Tab more intuitive](../issues/264) |  | no |
| [#265 UI: Enhance Builder with in-line documentation](../issues/265) |  | no |
| [#267 Improve Version reporting and tracking](../issues/267) |  | no |
| [#268 UI: Help Center](../issues/268) |  | no |
| [#280 Updating grafana to 12.0.0](../issues/280) |  | no |
| [#283  Consider switching Grafana from SQLITE to PostgreSQL and move initial config to provisioning files](../issues/283) |  | no |
| [#288 SQL database migration tool](../issues/288) |  | no |
| [#290 Display agent status](../issues/290) |  | no |
| [#292 Core routes cleanup](../issues/292) |  | no |
| [#294 Integrate CORA binaries with REST API](../issues/294) |  | no |
| [#295 new configuration of transcoder](../issues/295) |  | no |
| [#299 Improve automated build test](../issues/299) |  | no |
| [#301 Builder improvement: error checking](../issues/301) |  | no |
| [#302 Builder improvement: adding tooltips and new user help](../issues/302) |  | no |
| [#303 Builder improvement: Upgrading input fields generation for ARI parameters](../issues/303) |  | no |


Total: 25

## Defect Repairs

Specific issues with `bug` label:

| Ticket | Customer | Security-related | Criticality |
|--|--|--|--|
| [#1 Investigate potential scalability bottlenecks](../issues/1) |  | no | CRIT-3 |
| [#9 ANMS_EXP_AGT_001 (Agents): Date Filter](../issues/9) |  | no | CRIT-3 |
| [#18 ANMS_EXP_SYS_001 (User Profile): User Profile tabs](../issues/18) |  | no | CRIT-3 |
| [#20 Add support to anms-core for multiple dynamic configuration and service connection strategies](../issues/20) |  | no | CRIT-4 |
| [#42 ANMS_EXP_AGT_004 (Alerts): Alert IDs](../issues/42) |  | no | CRIT-3 |
| [#44 ANMS_EXP_AGT_004 (Alerts): Alert selection](../issues/44) |  | no | CRIT-4 |
| [#185 anms-core failure](../issues/185) |  | no | CRIT-3 |
| [#187 Improve initial default ADM load process](../issues/187) |  | no | CRIT-2 |
| [#206 update docs to include instruction on displaying version in UI](../issues/206) |  | no | CRIT-4 |
| [#220 dtnma-tools agent and manager SchedulerRunner segfault](../issues/220) |  | no | CRIT-3 |
| [#237 Status window for UI actions](../issues/237) |  | no | CRIT-3 |
| [#245 Submit in build tab does not refresh table](../issues/245) |  | no | CRIT-4 |
| [#246 JS dependencies (Node, Vue, etc.)](../issues/246) |  | no | CRIT-3 |
| [#253 UI has uncaught exception on failure to retrieve Agents listing](../issues/253) |  | no | CRIT-4 |
| [#255 ARI Transcoding Performance](../issues/255) |  | no | CRIT-2 |
| [#266 UI: Builder should better filter ARI dropdowns](../issues/266) |  | no | CRIT-3 |
| [#270 Caching sometimes causes build failures](../issues/270) |  | no | CRIT-4 |
| [#271 opensearch containers](../issues/271) |  | yes | CRIT-3 |
| [#272 ANMS_FUN_BLD_005 (Constants) – Obsolete Designation](../issues/272) |  | no | CRIT-4 |
| [#279 Broken network manager report URLs](../issues/279) |  | no | CRIT-4 |
| [#281 User friendly decommutation of received reports](../issues/281) |  | no | CRIT-2 |
| [#293 anms-core numpy error](../issues/293) |  | no | CRIT-4 |
| [#305 Improve anms-core REST API Erorr Handling/Reporting](../issues/305) |  | no | CRIT-3 |


Total: 23
* Total CRIT-2: 3
* Total CRIT-3: 11
* Total CRIT-4: 9

## Sustaining Activities

Specific issues with `sustainment` label:

| Ticket | Customer | Security-related |
|--|--|--|
| [#132 Resolve anms-ui dependency deprecations](../issues/132) |  | no |
| [#186 Bump ION version](../issues/186) |  | no |
| [#285 Monitor and Merge Dependabot PRs as needed](../issues/285) |  | yes |
| [#296 Postgres version upgrade](../issues/296) |  | no |
| [#298 Upgrade CodeQL actions](../issues/298) |  | no |
| [#307 Update third-party libraries: CAMP](../issues/307) |  | no |
| [#308 Update third-party libraries: ACE](../issues/308) |  | no |
| [#309 Update third-party libraries: Reftools](../issues/309) |  | no |
| [#310 Fix all Dependabot issues marked "Critical"](../issues/310) |  | yes |
| [#311 Fix all Dependabot issues marked "High"](../issues/311) |  | yes |


Total: 10

## Documentation

Specific issues with `documentation` label (and `documentation` label only):

| Ticket | Customer | Security-related |
|--|--|--|
| [#286 Update CHANGELOG](../issues/286) |  | no |
| [#306 Update Readme](../issues/306) |  | no |

Total: 2


Other documents:
* Test Plan & Procedures
* Test Report
* RDD
* TRR Presentation & DDR Presentation
* User Guide
* Product Guide


## Other

None.

## Deviations

None. 

# Release Plan Revision

|  | Commitments | Improvements | Defect Repairs | Sustaining Activities | Documentation | Other
|--|--|--|--|--|--|--
| First Approval (MGSSAITS-1665) | 0 | 25 | 23 | 10 | 2 | 0
| Second Approval |  |  |  |  |  |  |
| TRR |  |  |  |  |  |  |
| DDR |  |  |  |  |  |  |