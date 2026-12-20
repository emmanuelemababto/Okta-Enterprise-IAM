# Day 02B – Advanced IAM: RBAC, ABAC & Delegated Administration

## Business Problem
RockstarTech needs to restrict administrative privileges and automate access based on employee attributes while enforcing least privilege.

## Implementation
- Configured Help Desk Administrator permissions restricted to HR users.
- Created a custom HR Administrator role and resource set.
- Created custom attributes: Security Clearance and Access Tier.
- Configured attribute-based rules for automated privileged group assignments.
- Combined department and access-tier attributes to determine group membership.

## Troubleshooting
- Investigated failed automatic group assignments.
- Identified incorrect attribute values, variable names, and group configurations.
- Corrected the rule and verified successful automated group membership.

## Results
- Successfully verified attribute-based group assignment.
- Configured scoped administrative roles.
- Delegated administrator permission testing and Salesforce access validation remain pending.

## Skills Demonstrated
Okta Universal Directory, RBAC, ABAC, Delegated Administration, Custom Attributes, Resource Sets, Least Privilege, Access Automation, and IAM Troubleshooting.

## Evidence
Implementation and troubleshooting screenshots are available in the `screenshots` folder.
