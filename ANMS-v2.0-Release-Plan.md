The associated repository milestones are [ANMS v2.0](../milestone/3) 
and [ACE v2.0.0](https://github.com/JHUAPL-DTNMA/dtnma-ace/milestone/1)
and [CAMP v3.0.0](https://github.com/JHUAPL-DTNMA/dtnma-camp/milestone/1). Note that the ACE and CAMP repositories have transitioned to be under the JHUAPL-DTNMA organization instead of NASA-AMMOS; therefore, their tickets fall outside of the scope of this release plan. 

# Identification of Products

| AMMOS Configuration ID | Program Set Name | Program Set Version Number
|--|--|--
| 631.17 | Asynchronous Network Management System (ANMS) | 2.0

# Release Overview

This release includes the following categories of changes:

* Overall integration with DSN environment
* Compatibility with Podman and other containerization updates
* Transition development of ACE and CAMP from AMMOS to JHUAPL (specifically the JHUAPL-DTNMA Github organization)
* CRIT-3 bug fixes from issues identified in ANMSv1.1 testing
* Cleaning up SQL scripts
* Graphical User Interface (GUI) improvements
* Security updates to third-party packages, specifically the UI component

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

While the finalized PDF version of this release plan will contain the Work Resources and Margin section as well as Estimates in hours for Release Line Items, we have removed this section and these values in the Github wiki page to not have this information be publicly accessible. 

# Delivery Risks

Some of the UI changes are based on initial user feedback and need prototyping to settle on a detailed design.

# Release Activities

| Milestone | Scheduled Date
|--|--
| Test Readiness Review | 14 August 2025
| Delivery and Deployment Review | 23 October 2025

# Current Release Line Items

## Requirements

No specific issues.

## Improvements

Specific issues with `enhancement` label:

|Ticket|Customer|Estimate (hrs)|Security-related
|--|--|--|--
| [#38 EDDs: ARI selection on Build tab](../issues/38) |  |  | no
| [#77 Upload New, Valid ADM](../issues/77) |  |  | no
| [#106 Time-Based Rule: Control creation](../issues/106) |  |  | no
| [#134 Podman compatibility with ANMS](../issues/134) |  |  | no
| [#141 Support for standardized building of containers](../issues/141) |  |  | no
| [#142 Network ports in docker compose file](../issues/142) |  |  | no
| [#143 Remove usage of docker.sock in anms-core image](../issues/143) |  |  | no
| [#146 Podman: review usage of privileged and cap_add flags](../issues/146) |  |  | no
| [#152 Make ANMS functions accessible through backend API](../issues/152) |  |  | no
| [#153 Generalize Postgres SQL accessor API](../issues/153) |  |  | no
| [#167 Remove ION dependency](../issues/167) | | | no
| [#168 Consolidate core route to translate and send command](../issues/168) | | | no
| [#169 Provide a "light" deployment](../issues/169) | | | no
| [#171 Provide a direct-LDAP access control gateway](../issues/171)|  |  | no
| [#176 Eliminate nginx container](../issues/176)|  |  | no


## Defect Repairs

Specific issues with `bug` label:

|Ticket|Customer|Estimate (hrs)|Security-related
|--|--|--|--
| [#39 EDDs: EDDs with REF](../issues/39) |  |  | no
| [#112 Generate Reports: BP full report](../issues/112) |  |  | no
| [#121 no table generation](../issues/121) | |  | no
| [#140 Investigate purpose of Docker socket API](../issues/140)|  |  | no

## Sustaining Activities

Specific issues with `sustainment` label:

|Ticket|Customer|Estimate (hrs)|Security-related
|--|--|--|--
| [#103 Clean up SQL scripts under amp-sql](../issues/103)|  |  | no
| [#125 Fix docker image build warnings](../issues/125)|  |  | no
| [#126 Allow release building without starting containers](../issues/126)|  |  | no
| [#136 Fix all Dependabot issues marked "Critical"](../issues/136)|  |  | yes
| [#137 Fix all Dependabot issues marked "High"](../issues/137)|  |  | yes
| [#138 Fix all Dependabot issues marked "Moderate" Set 1](../issues/138)|  |  | yes
| [#139 Fix all Dependabot issues marked "Moderate" Set 2](../issues/139)|  |  | yes
| [#147 Update third-party libraries](../issues/147)|  |  | no
| [#148 Migrate CAMP repo](../issues/148) |  |  | no
| [#149 Migrate ACE repo](../issues/149) |  |  | no

## Documentation

Specific issues with `documentation` label:

|Ticket|Customer|Estimate (hrs)|Security-related
|--|--|--|--
| [#28 System Status: Stopping services](../issues/28)|  |  | no
| [#96 Manage Agents](../issues/96)|  |  | no
| [#105 Time-Based Rule: Displays](../issues/105)|  |  | no
| [#107 Time-Based Rule: parameter definition](../issues/107)|  |  | no
| [#118 ADM Listing: ANMS ADMs differ from earlier](../issues/118) |  |  | no
| [#144 Use volume mounts for docker/podman](../issues/144) |  |  | no
| [#151 Update documentation of ANMS backend API](../issues/151) |  |  | no

Other documents:
* Test Plan & Procedures
* Test Report
* RDD
* TRR Presentation & DDR Presentation
* User Guide
* Product Guide


## Other

N/A

## Deviations

Descoped issues following first approval

|Ticket|Customer|Estimate (hrs)|Security-related
|--|--|--|--
| [#3 Time-Based Rule: Edit String](../issues/3) |  |  | no
| [#25 Navigation: ARI Submission](../issues/25) |  |  | no
| [#32 Time-Based Rule: Cancel option](../issues/32) |  |  | no
| [#115 State-Based Rule: Cancel option](../issues/115) |  |  | no
| [#18 User Profile: User Profile tabs](../issues/18) |  |  | no
| [#19 User Profile: User Profile lacks cancel option](../issues/19) |  |  | no
| [#27 Navigation: Page refresh](../issues/27) |  |  | no
| [#65 SLIM integration: Infusion of Lab-approved documentation and templating standards](../issues/65)|  |  | no
| [#132 Resolve anms-ui dependency deprecations](../issues/132)|  |  | no


# Release Plan Revision

|  | Commitments | Improvements | Defect Repairs | Sustaining Activities | Documentation | Other
|--|--|--|--|--|--|--
| First Approval (MGSSAITS-1665) | 0 | 14 | 7 | 12 | 7 | 0
| Second Approval |  |  |  |  |  |  |
| TRR |  |  |  |  |  |  |
| DDR |  |  |  |  |  |  |
