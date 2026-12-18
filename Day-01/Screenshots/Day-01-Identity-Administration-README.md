# Day 01 – Identity Administration and Automation

## Implementation
- Configured Okta Universal Directory and created seven test users.
- Created three departmental groups: IT, HR, and Finance.
- Configured and activated three attribute-based group rules for automated user assignments.

## Troubleshooting

**Issue:** Users were not automatically assigned to their respective departmental groups.

**Root Cause:** Incorrect department attribute values prevented group rules from matching user profiles.

**Resolution Steps:**
1. Navigated to Directory → People and inspected user profiles.
2. Compared department attributes against group rule conditions.
3. Corrected inconsistent department attribute values.
4. Verified that all three group rules were active.
5. Validated automatic user assignments under Directory → Groups.

## Evidence and Results
- IT Group: 3 users.
- HR Group: 2 users.
- Finance Group: 2 users.
- All three group rules successfully activated.
- Screenshot evidence documented in the `Screenshots` folder.

## Business Value

Reduced manual identity administration, resolved attribute-based assignment errors, and established a foundation for RBAC, least privilege, and automated identity lifecycle management.
