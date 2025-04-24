The associated repository milestones are [ANMS v2.0](../milestone/3), [ACE v2.0.0](https://github.com/JHUAPL-DTNMA/dtnma-ace/milestone/1),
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
* Security updates to third-party packages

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

Note that in this release plan, we have deviated from v1.2 and revised the version to v2.0. This decision was made due to major compatibility issues between ANMS v1.1 and the new release with regards to updates in our third-party repos (CAMP and ACE) related to ARIs, ADMs, and database compatibility. 

Moreover, the finalized PDF version of the release plan for ANMS v1.2 contained the Work Resources and Margin section as well as Estimates in hours for Release Line Items, but we have removed this section and these values in the Github wiki page for ANMS v2.0 to not have this information be publicly accessible. 

# Delivery Risks

Previously, for ANMS v1.2, there were planned UI changes based on initial user feedback which would have needed prototyping to settle on a detailed design. However, to prioritize DSN infusion which focuses on the back end, we have removed UI enhancements and this delivery risk is no longer relevant. 


# Dependencies 

Certain RLIs are dependent on third party software:

* #147 - Upgrade third party libraries
* #148 - Migrate CAMP repo
* #149 - Migrate ACE repo

These all refer to the integration that must be done with our ACE and CAMP repositories. In other words, certain updates have to be performed on ACE and CAMP in order to be integrated with ANMS. Additionally, the following RLIs were generated due to updates of third-party libraries leading to potential security concerns:

* #136 Fix all Dependabot issues marked "Critical"
* #137 Fix all Dependabot issues marked "High"
* #138 Fix all Dependabot issues marked "Moderate" Set 1
* #139 Fix all Dependabot issues marked "Moderate" Set 2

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

|Ticket|Customer|Estimate (hrs)|Security-related|Deviation
|--|--|--|--|--
| [#38 EDDs: ARI selection on Build tab](../issues/38) |  |  | no | unchanged from v1.2
| [#77 Upload New, Valid ADM](../issues/77) |  |  | no | unchanged from v1.2
| [#106 Time-Based Rule: Control creation](../issues/106) |  |  | no | unchanged from v1.2
| [#134 Podman compatibility with ANMS](../issues/134) |  |  | no | unchanged from v1.2
| [#141 Support for standardized building of containers](../issues/141) |  |  | no | unchanged from v1.2
| [#142 Network ports in docker compose file](../issues/142) |  |  | no | unchanged from v1.2
| [#143 Remove usage of docker.sock in anms-core image](../issues/143) |  |  | no | unchanged from v1.2
| [#146 Podman: review usage of privileged and cap_add flags](../issues/146) |  |  | no | unchanged from v1.2
| [#152 Make ANMS functions accessible through backend API](../issues/152) |  |  | no | unchanged from v1.2
| [#167 Remove ION dependency](../issues/167) | | | no | new
| [#168 Consolidate core route to translate and send command](../issues/168) | | | no | new
| [#169 Provide a "light" deployment](../issues/169) | | | no | new
| [#171 Provide a direct-LDAP access control gateway](../issues/171)|  |  | no | new
| [#176 Eliminate nginx container](../issues/176)|  |  | no | new


## Defect Repairs

Specific issues with `bug` label:

|Ticket|Customer|Estimate (hrs)|Security-related|Deviation
|--|--|--|--|--
| [#39 EDDs: EDDs with REF](../issues/39) |  |  | no  | unchanged from v1.2
| [#112 Generate Reports: BP full report](../issues/112) |  |  | no  | unchanged from v1.2
| [#121 no table generation](../issues/121) | |  | no  | unchanged from v1.2
| [#140 Investigate purpose of Docker socket API](../issues/140)|  |  | no  | unchanged from v1.2

## Sustaining Activities

Specific issues with `sustainment` label:

|Ticket|Customer|Estimate (hrs)|Security-related|Deviation
|--|--|--|--|--
| [#103 Clean up SQL scripts under amp-sql](../issues/103)|  |  | no | unchanged from v1.2
| [#125 Fix docker image build warnings](../issues/125)|  |  | no | unchanged from v1.2
| [#126 Allow release building without starting containers](../issues/126)|  |  | no | unchanged from v1.2
| [#136 Fix all Dependabot issues marked "Critical"](../issues/136)|  |  | yes | unchanged from v1.2
| [#137 Fix all Dependabot issues marked "High"](../issues/137)|  |  | yes | unchanged from v1.2
| [#138 Fix all Dependabot issues marked "Moderate" Set 1](../issues/138)|  |  | yes | unchanged from v1.2
| [#139 Fix all Dependabot issues marked "Moderate" Set 2](../issues/139)|  |  | yes | unchanged from v1.2
| [#147 Update third-party libraries](../issues/147)|  |  | no | unchanged from v1.2
| [#148 Migrate CAMP repo](../issues/148) |  |  | no | unchanged from v1.2
| [#149 Migrate ACE repo](../issues/149) |  |  | no | unchanged from v1.2

## Documentation

Specific issues with `documentation` label:

|Ticket|Customer|Estimate (hrs)|Security-related|Deviation
|--|--|--|--|--
| [#28 System Status: Stopping services](../issues/28)|  |  | no  | unchanged from v1.2
| [#96 Manage Agents](../issues/96)|  |  | no  | unchanged from v1.2
| [#105 Time-Based Rule: Displays](../issues/105)|  |  | no  | unchanged from v1.2
| [#107 Time-Based Rule: parameter definition](../issues/107)|  |  | no  | unchanged from v1.2
| [#118 ADM Listing: ANMS ADMs differ from earlier](../issues/118) |  |  | no  | unchanged from v1.2
| [#144 Use volume mounts for docker/podman](../issues/144) |  |  | no  | unchanged from v1.2
| [#151 Update documentation of ANMS backend API](../issues/151) |  |  | no | unchanged from v1.2
| [#153 Generalize Postgres SQL accessor API](../issues/153) |  |  | no | unchanged from v1.2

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

The following RLIs are descoped issues from v1.2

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
