The associated repository milestones are [ANMS v3.0.0](https://github.com/NASA-AMMOS/anms/milestone/5), [ACE v2.3.0](https://github.com/JHUAPL-DTNMA/dtnma-ace/milestone/5), [CAMP v3.3.0](https://github.com/JHUAPL-DTNMA/dtnma-camp/milestone/5), and [Reftools 2.3.0](https://github.com/JHUAPL-DTNMA/dtnma-tools/milestone/6). Note that the ACE, CAMP, and dtnma-tools (Reftools) repositories have transitioned to be under the JHUAPL-DTNMA organization instead of NASA-AMMOS; therefore, their tickets fall outside of the scope of this release plan. 

# Identification of Products

| AMMOS Configuration ID | Program Set Name | Program Set Version Number
|--|--|--
| 631.17 | Asynchronous Network Management System (ANMS) | 3.0

# Release Overview

This release includes the following categories of changes:

* CRIT-2, CRIT-3, and CRIT-4 bug fixes from issues identified in ANMS v2.0 testing and from user input
* Updates to third-party libraries (security and otherwise)
* Numerous UI updates and porting Vue to Angular for improved user experience
* Backend fixes and enhancements 

Note that this release will include funding from outside sources. Due to both funding fluctuations and changes in staff, this release's scope was modified via a release plan revision in June 2026. Any de-scoped or newly added RLIs are explicitly marked throughout this document.

# Release Customers

This will affect users from the DSN exercising ANMS for their DTN roll-out.

# Controlling Documents

In addition to the JPL-managed [MGSS Controlling and Reference Documents](https://wiki.jpl.nasa.gov/display/MGSS/MGSS+Controlling+and+Reference+Documents), the following documents are being used for this release:

| Title | Document Number
|--|--
| MMCS Software Management Plan | DOC-000175 rev A
| ANMS Task Implementation Plan | DOC-002847
| MGSS Implementation and Maintenance Task Requirements | DOC-001455 rev I
| MGSS Controlling and Reference Document | version 1.3

# Process Deviations

Given that the development of ANMS is subcontracted to the Applied Physics Lab (APL), labor rates are proprietary. Individual line-item work estimates will not be provided as such estimates could potentially be used to "back out" labor rates for this task. In addition, this task is tracked in a Github wiki, and this information should not be publicly accessible. APL and AEM will monitor costs and immediately notify the Business Office if any concerns arise.

Moreover, if higher priority RLIs take more resources than originally estimated, lower priority items will be de-scoped to stay within budget via an approved release plan deviation.  Any issues will be relayed to the Business Office as soon as possible.

# Delivery Risks

None. 

# Dependencies 

Certain RLIs are dependent on third party software, those RLIs are as follows (and the associated dependency is listed in parentheses next to the RLI):

* [#246 JS dependencies (Node, Vue, etc.)](https://github.com/NASA-AMMOS/anms/issues/246) (Node.js v25.7.0 or v24.14.0 -- estimated, Vue 3)
* [#186 Bump ION version](https://github.com/NASA-AMMOS/anms/issues/186) (ION v4.1.3)
* [#307 Update third-party libraries: CAMP](https://github.com/NASA-AMMOS/anms/issues/307) (CAMP v3.3.0)
* [#308 Update third-party libraries: ACE](https://github.com/NASA-AMMOS/anms/issues/308) (ACE v2.3.0)
* [#309 Update third-party libraries: Reftools](https://github.com/NASA-AMMOS/anms/issues/309) (Reftools v2.3.0)

Additionally, the following RLIs were generated due to updates of third-party libraries leading to potential security concerns:

* [#285 Monitor and Merge Dependabot PRs as needed](https://github.com/NASA-AMMOS/anms/issues/285)
* [#310 Fix all Dependabot issues marked "Critical"](https://github.com/NASA-AMMOS/anms/issues/310)
* [#311 Fix all Dependabot issues marked "High"](https://github.com/NASA-AMMOS/anms/issues/311)

# Release Activities

| Milestone | Scheduled Date
|--|--
| Development Period of Performance | 27 February 2026 - 14 August 2026
| TRR Documentation Freeze | 28 August 2026
| Test Readiness Review | 03 September 2026
| DDR Documentation Freeze date | 09 October 2026
| Delivery and Deployment Review | 15 October 2026

# Current Release Line Items

## Requirements

No specific issues.

## Improvements

Specific issues with [`enhancement`](https://github.com/NASA-AMMOS/ANMS/issues?q=is%3Aissue%20milestone%3A%22ANMS%20v3.0.0%22%20label%3Aenhancement) label:

| Ticket | Customer | Security-related | Deviation
|--|--|--|--|
| [#1 Investigate potential scalability bottlenecks](https://github.com/NASA-AMMOS/anms/issues/1) |  | no | 
| [#145 Proxy Certificate handling cleanup for public distribution](https://github.com/NASA-AMMOS/anms/issues/145) |  | no | 
| [#177 Consider Publishing CI-built Docker/Podman Containers to ghcr.io](https://github.com/NASA-AMMOS/anms/issues/177) |  | no | 
| [#240 ADM Upload Page should allow for multiple files](https://github.com/NASA-AMMOS/anms/issues/240) |  | no | 
| [#247 Container Build Size Optimization](https://github.com/NASA-AMMOS/anms/issues/247) |  | no | 
| [#267 Improve Version reporting and tracking](https://github.com/NASA-AMMOS/anms/issues/267) |  | no | 
| [#268 UI: Help Center](https://github.com/NASA-AMMOS/anms/issues/268) |  | no | 
| [#280 Updating grafana to 12.0.0](https://github.com/NASA-AMMOS/anms/issues/280) |  | no | 
| [#282 Monitor Tab; Grafana UI Dashboard Enhancements](https://github.com/NASA-AMMOS/anms/issues/282) |  | no | new
| [#283 Consider switching Grafana from SQLITE to PostgreSQL and move initial config to provisioning files](https://github.com/NASA-AMMOS/anms/issues/283) |  | no |
| [#292 Core routes cleanup](https://github.com/NASA-AMMOS/anms/issues/292) |  | no | 
| [#295 new configuration of transcoder](https://github.com/NASA-AMMOS/anms/issues/295) |  | no | 
| [#299 Improve automated build test](https://github.com/NASA-AMMOS/anms/issues/299) |  | no | 
| [#317 (ANMS-UI) Port UI from VUE to Angular](https://github.com/NASA-AMMOS/anms/issues/317) |  | no | new
| [#358 (ANMS-UI) General UI usability improvements](https://github.com/NASA-AMMOS/anms/issues/358) |  | no | new

Total: 15

The "Deviation" column indicates if that particular RLI was present in the original version of this release plan submitted in February 2026 (in which case, the Deviation column is left blank) or if it was added during the revision in June 2026 (in which case it is noted as "new). Note that any RLIs that were in the original version of this RP but then *removed* during the revision are noted in the table found in the Deviations section at the bottom of this document.

It is also important to note that RLI #317 is a parent issue of twenty-one sub-tickets related to UI enhancements, which can be seen on the issue page for #317. These twenty-one tickets are a part of this release, but they were not included in this release plan, milestone, or any future documentation (like the ANMS monthly status sheet) because they are sub-tickets, and adding them all would be tedious and potentially cause confusion or complications.
  

## Defect Repairs

Specific issues with [`bug`](https://github.com/NASA-AMMOS/ANMS/issues?q=is%3Aissue%20milestone%3A%22ANMS%20v3.0.0%22%20label%3Abug) label:

| Ticket | Customer | Security-related | Criticality | Deviation
|--|--|--|--|--|
| [#9 ANMS_EXP_AGT_001 (Agents): Date Filter](https://github.com/NASA-AMMOS/anms/issues/9) |  | no | CRIT-3 |
| [#18 ANMS_EXP_SYS_001 (User Profile): User Profile tabs](https://github.com/NASA-AMMOS/anms/issues/18) |  | no | CRIT-3 |
| [#42 ANMS_EXP_AGT_004 (Alerts): Alert IDs](https://github.com/NASA-AMMOS/anms/issues/42) |  | no | CRIT-3 |
| [#185 anms-core failure](https://github.com/NASA-AMMOS/anms/issues/185) |  | no | CRIT-3 |
| [#187 Improve initial default ADM load process](https://github.com/NASA-AMMOS/anms/issues/187) |  | no | CRIT-3 |
| [#206 update docs to include instruction on displaying version in UI](https://github.com/NASA-AMMOS/anms/issues/206) |  | no | CRIT-4 |
| [#220 dtnma-tools agent and manager SchedulerRunner segfault](https://github.com/NASA-AMMOS/anms/issues/220) |  | no | CRIT-3 |
| [#237 Status window for UI actions](https://github.com/NASA-AMMOS/anms/issues/237) |  | no | CRIT-3 |
| [#245 Submit in build tab does not refresh table](https://github.com/NASA-AMMOS/anms/issues/245) |  | no | CRIT-4 |
| [#246 JS dependencies (Node, Vue, etc.)](https://github.com/NASA-AMMOS/anms/issues/246) |  | no | CRIT-3 |
| [#253 UI has uncaught exception on failure to retrieve Agents listing](https://github.com/NASA-AMMOS/anms/issues/253) |  | no | CRIT-4 |
| [#255 ARI Transcoding Performance](https://github.com/NASA-AMMOS/anms/issues/255) |  | no | CRIT-3 |
| [#266 UI: Builder should better filter ARI dropdowns](https://github.com/NASA-AMMOS/anms/issues/266) |  | no | CRIT-3 |
| [#270 Caching sometimes causes build failures](https://github.com/NASA-AMMOS/anms/issues/270) |  | no | CRIT-4 |
| [#271 opensearch containers](https://github.com/NASA-AMMOS/anms/issues/271) |  | yes | CRIT-3 |
| [#279 Broken network manager report URLs](https://github.com/NASA-AMMOS/anms/issues/279) |  | no | CRIT-4 |
| [#281 User friendly decommutation of received reports](https://github.com/NASA-AMMOS/anms/issues/281) |  | no | CRIT-3 |
| [#305 Improve anms-core REST API Erorr Handling/Reporting](https://github.com/NASA-AMMOS/anms/issues/305) |  | no | CRIT-3 |
| [#314 ADM Related errors in anms-core startup logs](https://github.com/NASA-AMMOS/anms/issues/314) |  | no | CRIT-4 |
| [#385 UI: Input validation for ARI builder text and CBOR fields](https://github.com/NASA-AMMOS/anms/issues/385) |  | no | CRIT-3 |
| [#387 [ANMS UI] Fix broken link to API docs page](https://github.com/NASA-AMMOS/anms/issues/387) |  | no | CRIT-4 |

No new bug RLIs were added during the RP revision, hence why that column is left blank.

Total: 21
* Total CRIT-3: 14
* Total CRIT-4: 7


## Sustaining Activities

Specific issues with [`sustainment`](https://github.com/NASA-AMMOS/ANMS/issues?q=is%3Aissue%20milestone%3A%22ANMS%20v3.0.0%22%20label%3Asustainment) label:

| Ticket | Customer | Security-related | Deviation
|--|--|--|--|
| [#132 Resolve anms-ui dependency deprecations](https://github.com/NASA-AMMOS/anms/issues/132) |  | no |
| [#186 Bump ION version](https://github.com/NASA-AMMOS/anms/issues/186) |  | no |
| [#285 Monitor and Merge Dependabot PRs as needed](https://github.com/NASA-AMMOS/anms/issues/285) |  | yes |
| [#296 Postgres version upgrade](https://github.com/NASA-AMMOS/anms/issues/296) |  | no |
| [#298 Upgrade CodeQL actions](https://github.com/NASA-AMMOS/anms/issues/298) |  | no |
| [#307 Update third-party libraries: CAMP](https://github.com/NASA-AMMOS/anms/issues/307) |  | no |
| [#308 Update third-party libraries: ACE](https://github.com/NASA-AMMOS/anms/issues/308) |  | no |
| [#309 Update third-party libraries: Reftools](https://github.com/NASA-AMMOS/anms/issues/309) |  | no |
| [#310 Fix all Dependabot issues marked "Critical"](https://github.com/NASA-AMMOS/anms/issues/310) |  | yes |
| [#311 Fix all Dependabot issues marked "High"](https://github.com/NASA-AMMOS/anms/issues/311) |  | yes |
| [#377 Docker build complaint about UID 9999 greater than SYS_UID_MAX](https://github.com/NASA-AMMOS/anms/issues/377) |  | no | new

Total: 11


## Documentation

Specific issues with [`documentation`](https://github.com/NASA-AMMOS/ANMS/issues?q=is%3Aissue%20milestone%3A%22ANMS%20v3.0.0%22%20label%3Adocumentation) label (and `documentation` label only):

| Ticket | Customer | Security-related | Deviation
|--|--|--|--|
| [#206 update docs to include instruction on displaying version in UI](../issues/206) |  | no | new
| [#254 User Friendly Upgrade Process](../issues/254) |  | no | new
| [#286 Update CHANGELOG](../issues/286) |  | no |
| [#306 Update Readme](../issues/306) |  | no |

Total: 4

Other documents:
* Test Plan & Procedures
* Test Report
* RDD
* User Guide
* Product Guide


## Other

None.

## Deviations

This release plan was revised in June 2026 and its changes are constituted thusly:

* Updated the milestone info at the top of the document
* Minor updates to the Release Overview and Dependencies sections
* RLIs #282, #317, and #358 were added to the table in the Improvements section, as well as follow-on explanations below the table
* Also in the Improvement section, RLIs #261, #264, #288, #301, #302, and #303 were removed (see table below)
* All these de-scoped RLIs were determined to be unnecessary for this release, aside from #264 which was closed as not planned/OBE. None of these de-scoped RLIs impact customer needs or requests
* The second row of the Release Plan Revision table at the bottom was updated accordingly

The following RLIs were de-scoped from the original release plan (from February 2026) as of June 2026:

| Ticket | Customer | Security-related | Deviation
|--|--|--|--|
| [#202 Add ADM Check to automated build tests](https://github.com/NASA-AMMOS/anms/issues/202) |  | no | DESCOPED
| [#254 User Friendly Upgrade Process](https://github.com/NASA-AMMOS/anms/issues/254) |  | no | not needed
| [#261 Log outgoing ADMs](https://github.com/NASA-AMMOS/anms/issues/261) |  | no | DESCOPED
| [#264 UI: Make resending ARIs from Build Tab more intuitive](https://github.com/NASA-AMMOS/anms/issues/264) |  | no | DESCOPED
| [#288 SQL database migration tool](https://github.com/NASA-AMMOS/anms/issues/288) |  | no | DESCOPED
| [#301 Builder improvement: error checking](https://github.com/NASA-AMMOS/anms/issues/301) |  | no | DESCOPED
| [#302 Builder improvement: adding tooltips and new user help](https://github.com/NASA-AMMOS/anms/issues/302) |  | no | DESCOPED
| [#303 Builder improvement: Upgrading input fields generation for ARI parameters](https://github.com/NASA-AMMOS/anms/issues/303) |  | no | DESCOPED

# Release Plan Revision

|  | Commitments | Improvements | Defect Repairs | Sustaining Activities | Documentation | Other
|--|--|--|--|--|--|--
| First Approval (MGSSAITS-1665) | 0 | 19 | 20 | 10 | 2 | 0
| Second Approval | 0 | 16 | 20 | 10 | 2 | 0
| TRR | 0 | 16 | 21 | 11 | 4 | 0
| DDR | 0 | 15 | 21 | 11 | 4 | 0