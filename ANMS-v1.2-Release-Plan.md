NOTE: This is the *draft* of the release plan which will be finished by the first week of October 2024

This document conforms to the MGSS Dynamic Release Planning Definition and Process.

The associated repository milestones are [ANMS v1.2](../milestone/3) 
and [ACE v2.0.0](https://github.com/JHUAPL-DTNMA/dtnma-ace/milestone/1)
and [CAMP v3.0.0](https://github.com/JHUAPL-DTNMA/dtnma-camp/milestone/1). Note the 01 January 2025 due date for the ACE and CAMP milestones. 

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
NOTE: Delete this section?

Hours allocated: ? sum

Hours available: ? total staff

Margin: ? hours, ?%

# Current Release Line Items

## Commitments

No specific issues.

## Improvements

Specific issues with `enhancement` label:

|Ticket|Customer|Estimate (hrs)|Security-related
|--|--|--|--
| [#134 Podman compatibility with ANMS](../issues/134) |  |  | no
|  |  |  | no
|  |  |  | no
|  |  |  | no

## Defect Repairs

Specific issues with `bug` label:

|Ticket|Customer|Estimate (hrs)|Security-related
|--|--|--|--
| [#121 no table generation](../issues/121) | |  | no
|  |  |  | no
|  |  |  | no
|  |  |  | no
|  |  |  | no
|  |  |  | no
|  |  |  | no
|  |  |  | no

## Sustaining Activities

Specific issues with `sustainment` label:

|Ticket|Customer|Estimate (hrs)|Security-related
|--|--|--|--
|  |  |  | no
|  |  |  | no
|  |  |  | yes
|  |  |  | yes
|  |  |  | yes
|  |  |  | yes
|  |  |  | yes

## Documentation

Specific issues with `documentation` label:

|Ticket|Customer|Estimate (hrs)|Security-related
|--|--|--|--
|  |  |  | no
|  |  |  | no

## Other

No specific issues.

# Release Plan Revision

|  | Commitments | Improvements | Defect Repairs | Sustaining Activities | Documentation | Other
|--|--|--|--|--|--|--
| First Approval (MGSSAITS-1665) |  |  |  |  |  |
| TRR |  |  |  |  |  |  |
| DDR |  |  |  |  |  |  |
