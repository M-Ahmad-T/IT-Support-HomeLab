# Northstar IT Service Desk configuration

## Space and customer portal

I created **Northstar IT Service Desk** (`NISD`) in Jira Service Management Cloud with the **Basic IT Service Management** template. The creation screen shows **Company-managed**, **Information technology (IT)** and **Open** space access. In the separate customer permissions screen, channel access showed **Restricted** to people directly invited to the space. I set the portal name, introduction and Northstar branding. The customer-facing portal displayed the introduction and warned users to keep passwords and confidential information out of requests. [Space creation](Screenshots/09-01-jira-space-creation.png) · [Customer permissions](Screenshots/09-02-restricted-customer-channel.png) · [Portal readback](Screenshots/09-09-northstar-customer-portal.png)

| Portal group | Request type | Work classification | Custom fields shown |
| --- | --- | --- | --- |
| Common Requests | General IT Support | Service request | Department and Business Impact are required. Computer Name is optional. Summary and the issue description are required. [Portal form](Screenshots/09-03-general-it-support-portal-form.png) |
| Logins and Accounts | Password Reset | Service request | Department, Username and Reset Reason are required. Computer Name and Additional information are optional. [Request form](Screenshots/09-05-password-reset-form-fields.png) |
| Logins and Accounts | Account and Login Issue | Incident | Department, Username, Login Issue and Business Impact are required. Computer Name and Attachment are optional. [Work type](Screenshots/09-04-account-login-incident-type.png) · [Submitted case fields](Screenshots/09-39-nisd-2-lockout-request.png) |
| Servers and Infrastructure | Request Folder Access | Service request | Department, Username, Drive or Folder Path, Access Request, Access Level, Manager Name and business justification are required. Supporting documents are optional. [Request form](Screenshots/09-07-folder-access-request-fields.png) |
| Servers and Infrastructure | Network Drive Issue | Incident | Department, Username, Drive or Folder Path, Network Drive Problem, issue description and Business Impact are required. Computer Name and Attachment are optional. [Request form](Screenshots/09-06-network-drive-incident-fields.png) |

The fields give the technician an account, device or path to check, and an indication of how work is affected. **Business Impact** offered **Unable to work**, **Able to work with limitations** and **Minor inconvenience**. The folder-access form captures the manager's name for follow-up. Its presence does not establish an approval workflow. [Portal group configuration](Screenshots/09-08-portal-group-configuration.png) · [Customer-facing request types](Screenshots/09-10-customer-portal-request-types.png)

## Technician queues and JQL

| Queue | Purpose |
| --- | --- |
| All open | Review the active workload across request types. |
| Unassigned Tickets | Find unresolved work that needs an owner. |
| My Open Tickets | Review the current agent's unresolved work. I renamed the **Assigned to me** queue and updated the filter. |
| Pending and Waiting for Customer | Review unresolved items on hold internally or waiting on a customer, oldest update first. |
| Resolved Tickets | Review items with a Resolution value, newest resolution first. Both **Resolved** and **Closed** items can appear. |
| Open tasks | Review open tasks separately from service requests and incidents. |

The template also provided **Open service requests**, **Unassigned service requests** and **My service requests** for request fulfilment, and **Open incidents**, **My incidents**, **Major incidents** and **Resolved incidents (last 7 days)** for incident triage and recent recovery review. The captures establish the queue names and example routing. The underlying filters for these default queues were not inspected. [General queue list](Screenshots/09-15-technician-queue-list.png) · [Service request view](Screenshots/09-28-nisd-1-initial-agent-view.png) · [Incident view](Screenshots/09-40-nisd-2-reporter-clarification.png)

**Unassigned Tickets.** The first draft used `NSIT` while Jira showed the queue belonged to Northstar IT Service Desk. I corrected the key to `NISD`. The first three lines below are visible in the corrected editor. The sort expression is visible in the earlier draft and was part of the intended query. The final editor's visible area stops after the third line. [Earlier draft](Screenshots/09-11-unassigned-queue-wrong-key.png) · [Corrected editor](Screenshots/09-12-unassigned-queue-corrected-key.png)

```jql
project = NISD
AND assignee IS EMPTY
AND resolution IS EMPTY
ORDER BY priority DESC, created ASC
```

**My Open Tickets.** The full query and the successful update are visible. [Saved query](Screenshots/09-13-my-open-tickets-jql.png)

```jql
project = NISD
AND assignee = currentUser()
AND resolution IS EMPTY
ORDER BY priority DESC, created ASC
```

**Pending and Waiting for Customer.** I expanded the initial waiting-only queue to include Pending. The full query and successful update are visible, and NISD-1 appeared in the queue while in Waiting for customer. [Saved query](Screenshots/09-18-pending-waiting-queue-jql.png) · [Queue readback](Screenshots/09-30-nisd-1-waiting-queue.png)

```jql
project = NISD
AND status IN ("Waiting for customer", "Pending")
AND resolution IS EMPTY
ORDER BY updated ASC
```

**Resolved Tickets.** The full query is visible during creation. After closure the queue showed all four cases with their Resolution values in the results. [Query editor](Screenshots/09-14-resolved-tickets-jql.png) · [Final queue](Screenshots/09-64-resolved-tickets-final-queue.png)

```jql
project = NISD
AND resolution IS NOT EMPTY
ORDER BY resolved DESC
```

Atlassian's references cover the field syntax, `currentUser()` and placing the ordering clause last. [JQL fields](https://support.atlassian.com/jira-software-cloud/docs/jql-fields/) · [JQL functions](https://support.atlassian.com/jira-service-management-cloud/docs/jql-functions/) · [JQL keywords](https://support.atlassian.com/jira-service-management-cloud/docs/jql-keywords/)

## Workflows reviewed

I reviewed and used the template-generated **Incident Management** and **Service Request Fulfilment** workflows. The diagrams show available paths. The individual case studies show the transitions exercised in the lab.

| Workflow | Captured statuses | How I used it |
| --- | --- | --- |
| Incident Management | Open, Work in Progress, Pending, Completed, Canceled, Closed | Investigated a service interruption, used Pending for clarification or authorisation, and recorded completed technical recovery. [Incident diagram](Screenshots/09-16-incident-workflow.png) |
| Service Request Fulfilment | Waiting for Support, Waiting for Customer, In Progress, Pending, Escalated, Resolved, Canceled, Closed | Acknowledged and fulfilled a request, used Waiting for Customer for follow-up, and resolved it before closure. [Service request diagram](Screenshots/09-17-service-request-workflow.png) |

## SLA goals, events and calendar

The intended Northstar goals are below. The **Time to first response** editor showed the full target series for Incidents and Service requests on **Sample 9-5 Calendar**. The **Time to resolution** screenshot showed the full series for Incidents on the same calendar. NISD-1 also showed 8h at Medium and 16h after changing to Low. The other Service request resolution rows were not captured. Jira labelled the bottom rows **All remaining priorities**, which covers Lowest in the five-priority design. [Incident response goals](Screenshots/09-21-first-response-targets.png) · [Service request response goals](Screenshots/09-20-service-request-first-response-targets.png) · [Incident resolution goals](Screenshots/09-24-incident-resolution-sla-targets.png) · [Medium request](Screenshots/09-28-nisd-1-initial-agent-view.png) · [Low request](Screenshots/09-29-nisd-1-assignment-priority-sla.png)

| Priority | First response | Resolution |
| --- | --- | --- |
| Highest | 15 min | 2h |
| High | 30 min | 4h |
| Medium | 1h | 8h |
| Low | 4h | 16h |
| Lowest | 8h | 24h |

| SLA | Conditions shown | Evidence limit |
| --- | --- | --- |
| Time to first response | Starts on **Issue Created**, no status pause condition shown, finishes on **Comment: For Customers**. | The completed indicator on NISD-1 verifies a first response. [Editor](Screenshots/09-22-first-response-sla-conditions.png) · [Ticket readback](Screenshots/09-37-nisd-1-closed-sla-and-internal-note.png) |
| Time to resolution | Starts on **Issue Created** or **Resolution: Cleared**, pauses on **Waiting for customer**, and finishes on **Resolution: Set**. | The pause condition is visible in the editor. NISD-1 showed a paused clock in Waiting for customer, but the capture was also outside business hours, so that check did not isolate the status condition. [Editor](Screenshots/09-23-resolution-sla-conditions.png) · [Ticket while waiting](Screenshots/09-32-nisd-1-customer-reply-still-waiting.png) |
| Time to close after resolution | Separate goal for Incidents and Service requests on **Sample 9-5 Calendar**. The captured targets were 24h Highest, 48h High, 60h Medium and 72h for remaining priorities. | NISD-1 showed the 72h close-after-resolution target with a completed indicator. Start and stop conditions were not captured. [Close-after-resolution goals](Screenshots/09-19-close-after-resolution-targets.png) · [Ticket readback](Screenshots/09-37-nisd-1-closed-sla-and-internal-note.png) |

![Northstar Business Hours calendar showing Darwin and weekday hours](Screenshots/09-25-northstar-business-hours.png)

*The calendar list shows **Northstar Business Hours**, Monday to Friday 09:00–17:00, with Jira default time zone **(GMT+09:30) Darwin**.*

I verified that the named calendar existed. The captured SLA goal rows still name **Sample 9-5 Calendar**. I could not verify that Northstar Business Hours was assigned to every SLA target or that both calendars had identical settings. Working-hour calendars count time within their configured periods, so a paused or zero business-time clock needs to be interpreted alongside the working schedule and ticket activity. [Atlassian Support — SLA calendars](https://support.atlassian.com/jira-service-management-cloud/docs/set-up-sla-calendars/) · [Atlassian Support — configuring SLAs](https://support.atlassian.com/jira-service-management-cloud/docs/create-an-sla/) · [Lab reports](Performance-Report.md)

[Part 9 walkthrough](README.md) · [Verification report](Verification-Report.md)
