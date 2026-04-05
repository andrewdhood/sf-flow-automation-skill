# Approval Process — Setup Checklist

> Use this checklist when building a new approval process. Some steps must
> be completed in order because later steps depend on earlier ones.

## 1. Prerequisites

- [ ] **Identify the object:** Which object will records be submitted for approval on?
- [ ] **Identify the approvers:** Who approves? (Manager, queue, specific user, role hierarchy)
- [ ] **Identify the criteria:** Which records should enter this approval process?
- [ ] **Create email templates FIRST:**
  - [ ] Submission notification template
  - [ ] Approval notification template
  - [ ] Rejection notification template
  - Path: Setup → Email Templates → New Template (or deploy via metadata)
- [ ] **Create any custom fields** needed for approval tracking (e.g., `Approval_Status__c`, `Approved_By__c`, `Approval_Date__c`)

## 2. Create the Approval Process

- [ ] **Navigate:** Setup → Approval Processes → [Select Object] → Create New Approval Process
- [ ] **Choose wizard:** Use Standard Setup Wizard (recommended for most cases) or Jump Start Wizard (simple single-step)
- [ ] **Configure basic settings:**
  - [ ] Process Name and Unique Name
  - [ ] Entry Criteria (filter or formula)
  - [ ] Record Editability: "Administrators Only" (recommended) or "Administrators OR Current Approver"
  - [ ] Approval Assignment Email Template

## 3. Configure Approval Steps

- [ ] **Step 1 (required):**
  - [ ] Step Name and criteria (all records, or filtered subset)
  - [ ] Assigned Approver: Let Submitter Choose / Related User Field / User or Queue / Manager
  - [ ] Routing: first response (any approver) vs unanimous (all must approve)
  - [ ] Delegated Approver: enable if approvers may be out of office
  - [ ] Rejection: Final Rejection or Go Back to Previous Step
- [ ] **Additional Steps (if needed):**
  - [ ] Step 2+: sequential approval (must approve Step 1 before Step 2)
  - [ ] Each step can have different approvers and criteria
  - [ ] Maximum 30 steps per approval process

## 4. Configure Actions

Actions fire at different lifecycle stages. Configure each:

- [ ] **Initial Submission Actions:**
  - [ ] Field Update: Set status to "Pending Approval"
  - [ ] Email Alert: Notify submitter of submission
  - [ ] Task: (optional) Create task for tracking
- [ ] **Final Approval Actions:**
  - [ ] Field Update: Set status to "Approved", set `Approved_By__c`, set `Approval_Date__c`
  - [ ] Email Alert: Notify submitter of approval
  - [ ] Unlock Record (if needed for post-approval edits)
- [ ] **Final Rejection Actions:**
  - [ ] Field Update: Set status to "Rejected"
  - [ ] Email Alert: Notify submitter of rejection with reason
- [ ] **Recall Actions (optional):**
  - [ ] Field Update: Reset status to draft
  - [ ] Email Alert: Notify approvers that submission was recalled

## 5. Activate and Test

- [ ] **Activate the approval process:** Approval Processes → [Process] → Activate
  - Only one approval process per object can be active at a time (with entry criteria, multiple can be active but only the first matching one runs)
- [ ] **Test the full lifecycle:**
  - [ ] Submit a record that meets entry criteria → verify submission actions fire
  - [ ] Approve the record → verify approval actions fire
  - [ ] Submit and reject a record → verify rejection actions fire
  - [ ] Submit and recall a record → verify recall actions fire
  - [ ] Submit a record that does NOT meet entry criteria → verify it's not submitted
- [ ] **Test as different users:**
  - [ ] Submitter
  - [ ] Approver
  - [ ] Delegated approver (if configured)
  - [ ] Admin
- [ ] **Verify email alerts** are sent to correct recipients with correct templates
- [ ] **Verify record locking** works as expected during approval

## 6. Integration with Flow (Optional)

- [ ] **Submit for Approval from Flow:**
  - Use the "Submit for Approval" core action element
  - Input: Record ID, Approval Process Name (optional), Submitter ID, Comments
  - Output: Instance ID, Status, errors
- [ ] **Query approval status from Flow:**
  - Get Records on `ProcessInstance` (WHERE TargetObjectId = record ID)
  - Check `Status` field: Pending, Approved, Rejected, Removed
- [ ] **Query pending work items:**
  - Get Records on `ProcessInstanceWorkitem` (WHERE ProcessInstance.TargetObjectId = record ID)

## 7. Deploy to Production

- [ ] **Deploy dependencies first:** Custom fields, email templates, queues, roles
- [ ] **Deploy the approval process** via change set or metadata API
- [ ] **Activate in production**
- [ ] **Test with a real record** in production
- [ ] **Communicate to approvers:** Explain the approval workflow, where to find pending approvals, how to delegate
