# KB-016 — Configuring Jira Service Management queues with JQL

Use this procedure to build a triage view in a company-managed Jira Service Management Cloud space. You need space administration permissions and representative work items for testing.

## Reference procedure

1. Open **Queues → Queue settings** and create or edit the queue. Give it a name that describes the action an agent should take. Confirm the queue's space before adding any explicit `project` clause. [Atlassian Support — create queues](https://support.atlassian.com/jira-service-management-cloud/docs/make-queues-for-your-team/)
2. Enter the JQL filter under **JQL** or **Advanced**. Use `assignee IS EMPTY` for unassigned work, `assignee = currentUser()` for the signed-in agent's work and `resolution IS EMPTY` for unresolved work. Add an `ORDER BY` at the end to define the triage order. [JQL fields](https://support.atlassian.com/jira-software-cloud/docs/jql-fields/) · [JQL functions](https://support.atlassian.com/jira-service-management-cloud/docs/jql-functions/) · [JQL keywords](https://support.atlassian.com/jira-service-management-cloud/docs/jql-keywords/)
3. Check a matching case and a case that should be excluded in the preview. Check column order and sorting. Save, reopen the queue, and retest moved or resolved work. For resolved queues, confirm the item has a saved Resolution field value. [Atlassian Support — resolution and reporting](https://support.atlassian.com/jira/kb/best-practices-on-using-the-resolution-field-in-jira-cloud/)

## Northstar example

The saved combined waiting queue used the following filter. NISD-1 appeared in the queue with Waiting for customer. In an earlier, separate queue draft I corrected `NSIT` to `NISD`. An empty preview alone does not establish that the queue is configured correctly. [Saved waiting query](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-18-pending-waiting-queue-jql.png) · [Waiting item](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-30-nisd-1-waiting-queue.png) · [Queue configuration and JQL examples](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Service-Desk-Configuration.md#technician-queues-and-jql)

```jql
project = NISD
AND status IN ("Waiting for customer", "Pending")
AND resolution IS EMPTY
ORDER BY updated ASC
```
