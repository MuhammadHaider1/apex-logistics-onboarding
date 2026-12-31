# Automated Customer Onboarding & SLA Tracker

## Business Scenario
**Company:** Apex Logistics Corp.  
When a sales rep closes a deal (`Opportunity` Stage changes to `Closed Won`), this automation upgrades the parent Account, prevents duplicate kickoff tasks, creates a high-priority onboarding task due in 5 days, and flags the Opportunity so the automation is idempotent.

## Solution Components
* **Custom Fields**
  * `Account.Onboarding_Status__c` (Picklist: `Not Started`, `In Progress`, `Completed`)
  * `Opportunity.Onboarding_Triggered__c` (Checkbox, default `Unchecked`)
* **Record-Triggered Flow:** `Opportunity_Closed_Won_Onboarding`
  * **Trigger:** `Opportunity` updated to `StageName = Closed Won` AND `Onboarding_Triggered__c = false`
  * **Update Parent Account:** Sets `Type = Customer - Direct` and `Onboarding_Status__c = In Progress`
  * **Duplicate Check:** Queries for an open `Task` on the Account with Subject containing `Onboarding Kickoff`
  * **Decision:** If no open task exists, creates a new `Task` (`Priority = High`, `Status = Not Started`, `ActivityDate = TODAY() + 5`, `OwnerId = {!$Record.OwnerId}`) and sets `Onboarding_Triggered__c = true` on the Opportunity

## Verification (All Passed)
1. **Happy Path:** Closing the first Opportunity updated the Account, created 1 Task due in 5 days, and checked `Onboarding_Triggered__c`.
2. **Duplicate Prevention:** Closing a second Opportunity on the same Account while the first Task remained open did not create a duplicate Task.
3. **Idempotency:** Editing the already-closed Opportunity did not re-trigger the flow.
