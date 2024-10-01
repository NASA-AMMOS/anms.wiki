NOTE: This is the *draft* of the release plan which will be finished by the first week of October 2024

This document conforms to the MGSS Dynamic Release Planning Definition and Process.

The associated repository milestones are [ANMS v1.2](../milestone/3) 
and [ACE v2.0.0](https://github.com/JHUAPL-DTNMA/dtnma-ace/milestone/1)
and [CAMP v3.0.0](https://github.com/JHUAPL-DTNMA/dtnma-camp/milestone/1). Note that the ACE and CAMP repositories have transitioned to be under the JHUAPL-DTNMA organization instead of NASA-AMMOS; therefore, their tickets fall outside of the scope of this release plan. 

# Identification of Products

| AMMOS Configuration ID | Program Set Name | Program Set Version Number
|--|--|--
| 631.17 | Asynchronous Network Management System (ANMS) | 1.2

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
| MGSS Implementation and Maintenance Task Requirements | DOC-001455 rev G

# Process Deviations

No deviations are planned.

# Delivery Risks

Some of the UI changes are based on initial user feedback and need prototyping to settle on a detailed design.

# Release Activities

| Milestone | Scheduled Date
|--|--
| Test Readiness Review | 22 May 2025
| Delivery and Deployment Review | 29 August 2025

# Work Resources and Margin

Hours allocated: ?/? sum (ANMS vs external)

Hours available: 370 total staff

Margin: ? hours, ?%

# Current Release Line Items

## Commitments

No specific issues.

## Improvements

Specific issues with `enhancement` label:

|Ticket|Customer|Estimate (hrs)|Security-related
|--|--|--|--
| [#3 Time-Based Rule: Edit String](../issues/3) |  | 24 | no
| [#25 Navigation: ARI Submission](../issues/25) |  |  | no
| [#32 Time-Based Rule: Cancel option](../issues/32) |  | 24 | no
| [#38 EDDs: ARI selection on Build tab](../issues/38) |  |  | no
| [#106 Time-Based Rule: Control creation](../issues/106) |  | 24 | no
| [#115 State-Based Rule: Cancel option](../issues/115) |  | 24 | no
| [#134 Podman compatibility with ANMS](../issues/134) |  | 48 | no
| [#141 Support for standardized building of containers](../issues/141) |  | 32 | no
| [#142 Network ports in docker compose file](../issues/142) |  | 16 | no
| [#143 Remove usage of docker.sock in anms-core image](../issues/143) |  | 24 | no
| [#146 Podman: review usage of privileged and cap_add flags](../issues/146) |  | 4 | no

## Defect Repairs

Specific issues with `bug` label:

|Ticket|Customer|Estimate (hrs)|Security-related
|--|--|--|--
| [#18 User Profile: User Profile tabs](../issues/18) |  |  | no
| [#19 User Profile: User Profile lacks cancel option](../issues/19) |  |  | no
| [#27 Navigation: Page refresh](../issues/27) |  |  | no
| [#39 EDDs: EDDs with REF](../issues/39) |  |  | no
| [#97 Time-Based Rule](../issues/97) |  |  | no
| [#98 Generate Reports: ADM table](../issues/98) |  |  | no
| [#110 Generate Reports: Setup](../issues/110) |  |  | no
| [#112 Generate Reports: BP full report](../issues/112) |  |  | no
| [#114 Report Templates](../issues/114) |  |  | no
| [#121 no table generation](../issues/121) | |  | no
| [#140 Investigate purpose of Docker socket API](../issues/140)|  |  | no

## Sustaining Activities

Specific issues with `sustainment` label:

|Ticket|Customer|Estimate (hrs)|Security-related
|--|--|--|--
| [#65 SLIM integration: Infusion of Lab-approved documentation and templating standards](../issues/65)|  |  | no
| [#103 Clean up SQL scripts under amp-sql](../issues/103)|  |  | no
| [#125 Fix docker image build warnings](../issues/125)|  |  | no
| [#126 Allow release building without starting containers](../issues/126)|  |  | no
| [#132 Resolve anms-ui dependency deprecations](../issues/132)|  |  | no
| [#133 Ongoing resolution of Dependabot security issues](../issues/133)|  |  | yes
| [#136 Fix all Dependabot issues marked "Critical"](../issues/136)|  |  | yes
| [#137 Fix all Dependabot issues marked "High"](../issues/137)|  |  | yes
| [#138 Fix all Dependabot issues marked "Moderate" Set 1](../issues/138)|  |  | yes
| [#139 Fix all Dependabot issues marked "Moderate" Set 2](../issues/139)|  |  | yes
| [#147 Update third-party libraries](../issues/147)|  |  | no

## Documentation

Specific issues with `documentation` label:

|Ticket|Customer|Estimate (hrs)|Security-related
|--|--|--|--
| [#25 Navigation: ARI Submission](../issues/25)|  |  | no
| [#28 System Status: Stopping services](../issues/28)|  |  | no
| [#96 Manage Agents](../issues/96)|  |  | no
| [#105 Time-Based Rule: Displays](../issues/105)|  |  | no
| [#107 Time-Based Rule: parameter definition](../issues/107)|  |  | no
| [#118 ADM Listing: ANMS ADMs differ from earlier](../issues/118) |  |  | no
| [#144 Use volume mounts for docker/podman](../issues/144) |  | 24 | no

## Other

No specific issues.

# Release Plan Revision

|  | Commitments | Improvements | Defect Repairs | Sustaining Activities | Documentation | Other
|--|--|--|--|--|--|--
| First Approval (MGSSAITS-1665) |  |  |  |  |  |
| TRR |  |  |  |  |  |  |
| DDR |  |  |  |  |  |  |
