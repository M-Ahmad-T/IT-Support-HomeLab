# KB-013 — Troubleshooting missing Jira resolution options

## Symptom and impact

In a company-managed Jira Cloud space, an agent opens **Resolve this issue** and the Resolution selector shows no choices. The Northstar lab notes recorded **No matches found** on NISD-1. The empty Jira admin list was captured, followed by the populated selector and a successful transition. An empty required field can block the transition. A work item without a Resolution value is treated as unresolved by Jira reporting even when its status appears finished. [Empty admin list](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-33-jira-empty-resolution-list.png) · [Atlassian Support — Resolution field behaviour](https://support.atlassian.com/jira/kb/best-practices-on-using-the-resolution-field-in-jira-cloud/)

## Reference procedure

1. Confirm the affected space, work item and transition. Reopen the selector with no search text to distinguish an empty list from a search that has no matches.
2. Ask a Jira administrator to review **Jira settings → Work items → Resolutions**. In this company-managed Jira Cloud environment, the list is managed at the site level. Check the effect on other workflows before adding or changing shared values. If the list already has entries, review the transition screen and how the workflow sets Resolution. [Atlassian Support — manage resolutions](https://support.atlassian.com/jira-cloud-administration/docs/add-edit-or-delete-resolutions/) · [Atlassian Support — configure workflow resolutions](https://support.atlassian.com/jira-cloud-administration/docs/configure-resolutions-in-a-jira-workflow/)
3. Add the approved values where missing. Retest the same transition on a suitable item. Check both the resulting **Status** and the saved **Resolution**, then confirm that the item appears in the resolved queue or report.

## Northstar lab result

The admin list showed these seven options after the change: **Done**, **Fixed**, **Duplicate**, **Cannot Reproduce**, **Won't Do**, **Canceled** and **No Action Required**. I retested the selector, resolved NISD-1 with **Done**, confirmed it remained set after closure, and checked the resolved queue. The other case studies also show **Fixed** in use. [Configured list](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-34-jira-configured-resolution-list.png) · [Populated selector](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-35-jira-resolution-options-retest.png) · [Resolved/Done](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-36-nisd-1-resolved-done.png) · [Final queue](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-64-resolved-tickets-final-queue.png) · [NISD-1 case study](../Support-Tickets/NISD-1-Service-Desk-Validation.md)
