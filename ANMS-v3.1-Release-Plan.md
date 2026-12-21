The associated repository milestones are [ANMS v3.1.0](https://github.com/NASA-AMMOS/anms/milestone/6), [ACE v2.5.0](https://github.com/JHUAPL-DTNMA/dtnma-ace/milestone/7), [CAMP v3.5.0](https://github.com/JHUAPL-DTNMA/dtnma-camp/milestone/6), and [Reftools 2.5.0](https://github.com/JHUAPL-DTNMA/dtnma-tools/milestone/8). Note that the ACE, CAMP, and dtnma-tools (Reftools) repositories have transitioned to be under the JHUAPL-DTNMA organization instead of NASA-AMMOS; therefore, their tickets fall outside of the scope of this release plan. 

# Identification of Products

| AMMOS Configuration ID | Program Set Name | Program Set Version Number
|--|--|--
| 631.17 | Asynchronous Network Management System (ANMS) | 3.1

# Release Overview

This release includes the following categories of changes:

* Vulnerability fixes suggested by the NASA Vulnerability Disclosure Program and other general security updates
* CRIT-3 and CRIT-4 bug fixes from issues identified in ANMS v3.0 testing and from user input
* Updates to third-party libraries 

Moreover, this release will include a change in the formal documentation review process, marking a shift from doing doc review within the internal JPL system to using the [anms-docs](https://github.com/NASA-AMMOS/anms-docs) repo, to keep doc review as open source as possible. The review process will be documented in detail *prior* to the start of the review so that all reviewers will know how to perform the review and so the MGSS IMSE will know how to obtain the final documents (so they can be archived).

Note that this release will include some funding from outside sources. 

# Release Customers

This will affect users from the DSN exercising ANMS for their DTN roll-out, as well as Tolero Networks.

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

* [#425 Update third-party libraries: CAMP, ACE, Reftools](https://github.com/NASA-AMMOS/anms/issues/425) (CAMP v3.5.0, ACE 2.5.0, Reftools 2.5.0)

Additionally, the following RLIs were generated due to updates of third-party libraries leading to potential security concerns:

* [#416 fix all dependabot issues marked critical](https://github.com/NASA-AMMOS/anms/issues/416) 
* [#417 fix all dependabot issues marked high](https://github.com/NASA-AMMOS/anms/issues/417) 
* [#418 fix all dependabot issues marked moderate](https://github.com/NASA-AMMOS/anms/issues/418) 
* [#419 fix all dependabot issues marked low](https://github.com/NASA-AMMOS/anms/issues/419) 

# Release Activities

| Milestone | Scheduled Date
|--|--|
| Development Period of Performance | 20 November 2026 - 30 March 2027
| TRR Documentation Freeze | 09 April 2027
| Test Readiness Review | 15 April 2027
| DDR Documentation Freeze date | 21 May 2027
| Delivery and Deployment Review | 27 May 2027

# Current Release Line Items

## Requirements

No specific issues.

## Improvements

No specific issues.

## Defect Repairs

Specific issues with [`bug`](https://github.com/NASA-AMMOS/ANMS/issues?q=is%3Aissue%20milestone%3A%22ANMS%20v3.0.0%22%20label%3Abug) label:

| Ticket | Customer | Security-related | Criticality 
|--|--|--|--|
| [#399 Warning when building images](https://github.com/NASA-AMMOS/anms/issues/399) |  | no | CRIT-4 
| [#406 User settings in UI](https://github.com/NASA-AMMOS/anms/issues/406) |  | no | CRIT-4 
| [#423 ARI text encoder stack overflow error in CACE](https://github.com/NASA-AMMOS/anms/issues/423) |  | no | CRIT-3 
| [#424 amp-manager image builds QCBOR without the dtnma-tools nesting-depth patch](https://github.com/NASA-AMMOS/anms/issues/424) |  | no | CRIT-4
| [#426 Production docker compose should only expose port 443](https://github.com/NASA-AMMOS/anms/issues/426) |  | yes | CRIT-3
| [#427 Resolve vulnerability VDP-3315](https://github.com/NASA-AMMOS/anms/issues/427) |  | yes | CRIT-2
| [#428 Resolve vulnerability VDP-3322](https://github.com/NASA-AMMOS/anms/issues/428) |  | yes | CRIT-4

Total: 7

## Sustaining Activities

Specific issues with [`sustainment`](https://github.com/NASA-AMMOS/ANMS/issues?q=is%3Aissue%20milestone%3A%22ANMS%20v3.0.0%22%20label%3Asustainment) label:

| Ticket | Customer | Security-related | Deviation
|--|--|--|--|
| [#373 Address ruff warnings](https://github.com/NASA-AMMOS/anms/issues/373) |  | no |
| [#416 fix all dependabot issues marked critical](https://github.com/NASA-AMMOS/anms/issues/416) |  | yes |
| [#417 fix all dependabot issues marked high](https://github.com/NASA-AMMOS/anms/issues/417) |  | yes |
| [#418 fix all dependabot issues marked moderate](https://github.com/NASA-AMMOS/anms/issues/418) |  | yes |
| [#419 fix all dependabot issues marked low](https://github.com/NASA-AMMOS/anms/issues/419) |  | yes |
| [#425 Update third-party libraries: CAMP, ACE, and Reftools](https://github.com/NASA-AMMOS/anms/issues/425) |  | no |

Total: 6


## Documentation

No documentation tickets are currently in this repository, although there are relevant tickets in the anms-docs repo.

Other documents:
* Test Plan & Procedures
* Test Report
* RDD
* User Guide
* Product Guide


## Other

None.

## Deviations

None.

# Release Plan Revision

|  | Commitments | Improvements | Defect Repairs | Sustaining Activities | Documentation | Other
|--|--|--|--|--|--|--
| First Approval | 0 | 0 | 7 | 6 | 0 | 0
| Second Approval | 0 |  |  |  |  | 0
| TRR | 0 |  |  |  |  | 0
| DDR | 0 |  |  |  |  | 0