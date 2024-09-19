NOTE: This is the *draft* of the release plan which will be finished by the first week of October 2024

This document conforms to the MGSS Dynamic Release Planning Definition and Process.

The associated repository milestones are [ANMS v1.2](../milestone/3) 
and [ACE v1.0.1](../../anms-ace/milestone/1)
and [CAMP v2.1.0](../../anms-camp/milestone/1). (need to update links to DTNMA ACE and CAMP repos)

# Identification of Products

| AMMOS Configuration ID | Program Set Name | Program Set Version Number
|--|--|--
| ? | Asynchronous Network Management System (ANMS) | 1.2

# Release Overview

This release includes the following categories of changes:

* Transition development of ACE and CAMP from AMMOS to JHUAPL (specifically the DTNMA Github organization)
* CRIT-3 bug fixes from issues identified in ANMSv1.1 testing
* Cleaning up SQL scripts
* Graphical User Interface (GUI) Improvements
* Security updates to third-party packages, specifically in the UI component

# Release Customers

This will affect users from the DSN exercising the ANMS for their DTN roll-out.

# Controlling Documents

In addition to the JPL-managed [MGSS Controlling and Reference Documents](https://wiki.jpl.nasa.gov/display/MGSS/MGSS+Controlling+and+Reference+Documents), the following documents are being used for this release:

| Title | Document Number
|--|--
| Management Plan | DOC-000175 rev A
| Task Implementation Plan | DOC-002847
| MGSS Implementation and Maintenance Task Requirements | DOC-001455 rev F

# Process Deviations

No deviations are planned.

# Delivery Risks

Some of the UI changes are based on initial user feedback and need prototyping to settle on a detailed design.

# Release Activities

| Milestone | Scheduled Date
|--|--
| Test Readiness Review | ?
| Delivery and Deployment Review | 29 August 2025

# Work Resources and Margin

Hours allocated: ? sum

Hours available: ? total staff

Margin: ? hours, ?%

# Current Release Line Items

## Commitments

No specific issues.

NOTE: The rest of the page is copied data from ANMS v1.1 release plan and needs to be properly updated

## Improvements

Specific issues with `enhancement` label:

|Ticket|Customer|Estimate (hrs)|Security-related
|--|--|--|--
| [#54 Agent details modal](../issues/54) |  | 32 | no
| [#55 Move agent management controls into modal](../issues/55) |  | 32 | no
| [#56 Filter ARI builder input on "ctrl"](../issues/56) |  | 8 | no
| [CAMP #2 C headers don't have C++ extern wrapper](../../anms-camp/issues/2) |  | 1 | no

## Defect Repairs

Specific issues with `bug` label:

|Ticket|Customer|Estimate (hrs)|Security-related
|--|--|--|--
| [#121 no table generation](../issues/121) | | 16 | no
| ... | | |
| [#2 nm adding reports to ctlr table](../issues/2) |  | 16 | no
| [#11 ION NM fails to handle hex string with blank space](../issues/11) |  | 8 | no
| [#22 dedicated component builders](../issues/22) |  | 48 | no
| [#23 Improve accessibility of UI](../issues/23) |  | 16 | no
| [#29 ANMS_FUN_DAP_002 (Received Reports): Missing reports](../issues/29) |  | 16 | no
| [#41 ANMS_FUN_DAP_004 (Message Groups): Incomplete results](../issues/41) |  | 16 | no

## Sustaining Activities

Specific issues with `sustainment` label:

|Ticket|Customer|Estimate (hrs)|Security-related
|--|--|--|--
| [#52 Update RHEL version for AMMOS compatibility](../issues/52) |  | 16 | no
| [#53 Update docker and docker compose for support compatibility](../issues/53) |  | 6 | no
| [#57 Fix Code scanning issue Set number 1](../issues/57) |  | 8 | yes
| [#58 Fix Code scanning issue Set number 2](../issues/58) |  | 8 | yes
| [#59 Fix Code scanning issue Set number 3](../issues/59) |  | 8 | yes
| [#60 Fix Code scanning issue Set number 4](../issues/60) |  | 8 | yes
| [#61 Fix Code scanning issue Set number 5](../issues/61) |  | 8 | yes

## Documentation

Specific issues with `documentation` label:

|Ticket|Customer|Estimate (hrs)|Security-related
|--|--|--|--
| [ACE #3 Add environment uses to the CLI tool doc](../../anms-ace/issues/3) |  | 1 | no
| [CAMP #4 Add environment uses to the CLI tool doc](../../anms-camp/issues/4) |  | 1 | no

## Other

No specific issues.

# Last Approved Release Line Items

This table counts tickets in earlier revisions of this Release Plan.

|  | First Approval | At TRR | At DDR
|--|--|--|--
| Commitments | 0 | 0 | 0
| Improvements | [54](https://github.com/NASA-AMMOS/anms/issues/54) | Add [113](https://github.com/NASA-AMMOS/anms/issues/113)
| | [55](https://github.com/NASA-AMMOS/anms/issues/55)
| | [56](https://github.com/NASA-AMMOS/anms/issues/56)
| | [CAMP #2](https://github.com/NASA-AMMOS/anms-camp/issues/2)
| Defect Repairs | [2](https://github.com/NASA-AMMOS/anms/issues/2) | Add [5](https://github.com/NASA-AMMOS/anms/issues/5)
| | [11](https://github.com/NASA-AMMOS/anms/issues/11) | Add [88](https://github.com/NASA-AMMOS/anms/issues/88)
| | [22](https://github.com/NASA-AMMOS/anms/issues/22) | Add [94](https://github.com/NASA-AMMOS/anms/issues/94)
| | [23](https://github.com/NASA-AMMOS/anms/issues/23) | Add [111](https://github.com/NASA-AMMOS/anms/issues/111)
| | [29](https://github.com/NASA-AMMOS/anms/issues/29) | Add [116](https://github.com/NASA-AMMOS/anms/issues/116)
| | [41](https://github.com/NASA-AMMOS/anms/issues/41) | Add [117](https://github.com/NASA-AMMOS/anms/issues/117)
| Sustaining Activities | [52](https://github.com/NASA-AMMOS/anms/issues/52) | Add [51](https://github.com/NASA-AMMOS/anms/issues/51)
| | [53](https://github.com/NASA-AMMOS/anms/issues/53) | Add [73](https://github.com/NASA-AMMOS/anms/issues/73)
| | [57](https://github.com/NASA-AMMOS/anms/issues/57)
| | [58](https://github.com/NASA-AMMOS/anms/issues/58)
| | [59](https://github.com/NASA-AMMOS/anms/issues/59)
| | [60](https://github.com/NASA-AMMOS/anms/issues/60)
| | [61](https://github.com/NASA-AMMOS/anms/issues/61)
| Documentation |  [ACE #3 ](https://github.com/NASA-AMMOS/anms-ace/issues/3) |
| | [CAMP #4 ](https://github.com/NASA-AMMOS/anms-camp/issues/4)
| Other |  |

# Release Plan Revision

|  | Commitments | Improvements | Defect Repairs | Sustaining Activities | Documentation | Other
|--|--|--|--|--|--|--
| First Approval (MGSSAITS-1665) | 0 | 4 | 6 | 7 | 2 |0
| TRR | 0 | 4 | 6 | 9 | 2 | 0 |
| DDR | 0 | 5 | 12 | 9 | 2 | 0 |
