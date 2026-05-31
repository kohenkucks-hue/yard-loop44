# Yard Loop Backend CRM Operations V7 Patch Notes

## Purpose
This patch fixes the backend CRM issues found during V6 testing while keeping the public website layout/pages untouched.

## Fixed / Added

### 1. Submit Estimate Workflow
- Added a clear **Submit Estimate** button at the bottom of the estimator.
- Separated actions:
  - **Save Draft** = saves a draft estimate.
  - **Submit Estimate** = sends estimate into CRM workflow.
  - **Signed Contract / Activate** = final close/activation action.
- Submitted estimates now enter CRM as estimates/leads/customers as appropriate.
- Below-margin submitted estimates automatically create an owner approval request instead of disappearing.

### 2. Owner Approval Workflow
- Owner approval requests now carry a type field: Estimate or Contractor.
- Below-margin / high-discount estimates can be submitted for owner approval.
- Owner approval center now handles both estimate approvals and contractor approvals.
- Owner can approve, reject, or counter-price estimate approvals.

### 3. Capacity Warning Behavior
- Warning mode should not block estimate submission.
- Strict mode still blocks signing/activation when no approved contractor capacity exists.
- Capacity warnings now display as warnings unless strict mode is selected.

### 4. Frequency Pricing Controls
- Replaced the hard-to-edit frequency string with labeled boxes.
- For each service/frequency, owner can edit:
  - Frequency label
  - Annual service count
  - Exact points for that frequency
  - Exact contractor cost for that frequency
- Blank exact points/cost still uses automatic calculation from base points/cost.
- This is designed so windows 2x/year, 4x/year, quarterly, etc. can each have their own point/cost value.

### 5. Contractor Creation / Approval / Capacity
- Owner can add a contractor as Prospect or Approved.
- Prospect contractors create an approval item.
- Approved contractors automatically add capacity for their service/area.
- Approving a contractor from the approval center updates contractor status and capacity.
- Contractor dashboard should now show contractor records more clearly.

## What to Test First
1. Log in as owner.
2. Go to Pricing and set Capacity Enforcement to Warning Only.
3. Edit Window Cleaning frequency boxes.
4. Create estimate with Standard Property + Window Cleaning 4x/year.
5. Confirm points update from the frequency box.
6. Click Submit Estimate.
7. Confirm it appears in Leads / Estimates / Dashboard workflow.
8. Create below-margin estimate.
9. Click Submit Estimate.
10. Confirm it appears in Owner Approval Center.
11. Add a contractor as Prospect.
12. Confirm contractor approval item appears.
13. Approve contractor.
14. Confirm contractor becomes Approved and capacity is added.
15. Switch capacity enforcement to Strict only after approved contractors exist.

## Notes
Public website design was not intentionally changed in this patch. This patch focuses on backend CRM operations only.
