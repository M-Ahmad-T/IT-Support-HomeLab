# NISD-1 — Service desk validation

| Item | Case details |
| --- | --- |
| Request type | General IT Support · Service request |
| Reporter and test device | James Wilson, Finance · Desktop01 |
| Business impact | Minor inconvenience. The customer requested a functionality check and needed no technical repair. |
| Assignment and priority | Initially unassigned and Medium. I assigned it to myself and changed it to Low. |
| Final state | **Closed** · Resolution **Done** |

## Intake and communication

I submitted a test request from the simulated customer account and checked that the portal returned NISD-1 in **Waiting for support**. In the separate agent view, the request contained the same reporter, department, device and impact. After assigning it to myself, I moved it to **In Progress** and sent a public acknowledgement. [Portal confirmation](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-27-nisd-1-portal-submission.png) · [Initial agent view](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-28-nisd-1-initial-agent-view.png) · [Assignment and priority](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-29-nisd-1-assignment-priority-sla.png)

I used **Pending** and then the **Respond to customer** transition to **Waiting for customer**. The portal exposed the public replies and status changes. My closure note was saved with the lock icon in the agent view. The captured customer activity and saved agent note establish the distinction between public replies and an internal note. An invite email was captured separately. For ticket notifications, the posted reply supplies the customer's confirmation in the simulation. A ticket-notification inbox capture was unavailable. [Invitation excerpt](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-26-customer-portal-invitation.png) · [Customer activity](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-31-nisd-1-customer-visible-activity.png) · [Saved internal note](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-37-nisd-1-closed-sla-and-internal-note.png)

![NISD-1 shows a posted customer reply while still in Waiting for customer](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-32-nisd-1-customer-reply-still-waiting.png)

*The customer confirmed portal access and email notification receipt. The ticket still showed Waiting for customer after the reply. I did not verify a return-to-support automation rule.*

## Resolution and SLA outcome

The lab notes record **No matches found** in the resolution selector. Jira administration showed an empty **View Resolutions** table. After I configured the options, the selector included **Done** and Jira showed NISD-1 as **Resolved** with resolution **Done**. I then closed the ticket and checked its final state. [Empty resolutions](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-33-jira-empty-resolution-list.png) · [Retest](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-35-jira-resolution-options-retest.png) · [Resolved state](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-36-nisd-1-resolved-done.png) · [Closed state](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-37-nisd-1-closed-sla-and-internal-note.png)

The completed ticket showed green checks for the Low-priority **Time to first response** (within **4h**), **Time to resolution** (within **16h**) and **Time to close after resolution** (within **72h**). Those are targets, not elapsed times. [Ticket SLA readback](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-37-nisd-1-closed-sla-and-internal-note.png)

The test showed why I check customer and agent views separately and verify the Resolution field independently of the workflow status. [Missing resolutions KB](../Knowledge-Base/KB-013-Troubleshooting-Jira-Resolution-Options.md) · [Part 9 walkthrough](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/README.md)
