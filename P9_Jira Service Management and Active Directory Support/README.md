# Part 9 — Jira Service Management and Active Directory Support

## Objective

I added a Jira Service Management help desk to my Northstar home lab. I wanted to follow a request from customer intake through triage, troubleshooting, communication and closure, and verify the Windows account change separately from the Jira status.

## Lab environment

| Component | Lab details |
| --- | --- |
| Business scenario | Northstar Technologies, a fictional organisation. I worked as the lab technician, Muhammad Ahmad, with James Wilson as the simulated portal customer. Kevin was the affected IT employee in the three domain account cases. |
| Service desk | Jira Service Management Cloud · **Northstar IT Service Desk** (`NISD`) · company-managed |
| Windows lab | Oracle VirtualBox · Windows Server 2022 domain controller `DC-01` · Windows 11 workstation `Desktop01` · `northstar.com` (`NORTHSTAR`) |
| Administration and diagnostics | AD DS, Active Directory Users and Computers, Windows PowerShell and Event Viewer. Group Policy supplied the existing account-policy context. |
| Service calendar | Northstar Business Hours, Darwin (GMT+09:30), Monday–Friday 09:00–17:00. The captured SLA goal rows show Sample 9-5 Calendar. |

[Northstar lab and Jira Cloud topology](../Network-Diagrams/AD%20administration%20with%20JIRA.png) · [Part 5 account policies](../P5_Group%20Policy%20and%20Account%20Troubleshooting/README.md)

## 1. Configure the service desk

I created the space from the Basic IT Service Management template, customised the portal and reviewed its restricted customer channel. I grouped five request types under **Common Requests**, **Logins and Accounts**, and **Servers and Infrastructure**. I added intake fields such as Department, Username, Computer Name and Business Impact so I could compare what the reporter entered with the affected account, device and actual sign-in message. [Space setup](Screenshots/09-01-jira-space-creation.png) · [Customer permissions](Screenshots/09-02-restricted-customer-channel.png) · [Field and request type details](Service-Desk-Configuration.md#space-and-customer-portal)

![Northstar IT Service Desk customer portal and its introductory instructions](Screenshots/09-09-northstar-customer-portal.png)

*The live portal displays the Northstar introduction and tells customers to keep passwords and confidential information out of requests.*

## 2. Organise triage, workflows and SLAs

I created or adjusted queues for unassigned, assigned, waiting and resolved work. I corrected an early queue query from `NSIT` to `NISD` and verified the saved JQL for **My Open Tickets** and **Pending and Waiting for Customer**. I reviewed and used the template incident and service request workflows. The incident path supported diagnosing and restoring access, while the service request path included customer follow-up and fulfilment. [Queue filters and workflow evidence](Service-Desk-Configuration.md#technician-queues-and-jql)

I reviewed priority-based first-response and resolution targets, recorded the customer-wait pause condition, and verified that the Darwin business-hours calendar existed. A separate SLA measured time to close after resolution. I recorded the Sample 9-5 Calendar shown on the SLA goal rows separately from the Northstar calendar. [SLA goals, events and calendar](Service-Desk-Configuration.md#sla-goals-events-and-calendar)

## 3. Validate the customer and agent experience

I submitted NISD-1 as James, then opened it in the agent view, assigned it to myself and lowered the priority from Medium to Low to reflect the minor impact. I used public replies, an internal note and the Pending and Waiting for customer transitions. James confirmed he could access the request and received the notifications. The posted reply arrived while the ticket still showed **Waiting for customer**. [Service desk validation case study](../Support-Tickets/NISD-1-Service-Desk-Validation.md)

The first resolution attempt exposed an empty resolution configuration. I checked the Jira administration list, configured resolution values and verified that NISD-1 resolved with **Done** before I closed it. [Missing resolution options investigation](../Knowledge-Base/KB-013-Troubleshooting-Jira-Resolution-Options.md)

## 4. Investigate and verify domain account cases

I used the ticket intake and simulated identity checks to identify the affected account. I compared Windows sign-in messages with PowerShell directory results and correlated the lockout and disablement with their Security log events. I recorded directory state, client responses and simulated customer confirmations separately.

| Case | Technical finding and recovery evidence |
| --- | --- |
| [NISD-2 — Account lockout](../Support-Tickets/NISD-2-Active-Directory-Account-Lockout.md) | Kevin was enabled but locked out. Event 4740 identified DESKTOP01 as the caller. After the unlock, PowerShell showed `LockedOut = False` and `whoami` showed `northstar\kevin` on Windows 11. |
| [NISD-3 — Domain password reset](../Support-Tickets/NISD-3-Domain-Password-Reset.md) | ADUC confirmed the reset. `pwdLastSet = 0` and the client prompt confirmed the mandatory change. Windows accepted the new password and the DC reported a later `PasswordLastSet`. |
| [NISD-4 — Disabled employee account](../Support-Tickets/NISD-4-Disabled-Employee-Account.md) | Windows showed a disabled account, PowerShell showed `Enabled = False` and Event 4725 identified the administrative subject. After reactivation, PowerShell showed `Enabled = True` and the reporter confirmed access in the simulation. |

![Windows PowerShell in the restored client session returns northstar\kevin](Screenshots/09-46-nisd-2-domain-session.png)

*The workstation's `whoami` output verifies the domain identity in the lockout retest. The other two cases have their own validation records.*

## 5. Review the service desk results

The final queue showed four closed cases with **Done** or **Fixed**. Jira's **Created vs Resolved** report showed four created and four resolved in the past 48 hours. A separate **SLA met vs breached** report showed four met and zero breached in the past seven days. I kept those windows separate and treated the SLA counts as the scope of the captured report. [Performance report](Performance-Report.md)

## Skills demonstrated and lessons learned

- I configured portal intake, JQL queues and priority-based service targets, then validated the workflow from both customer and agent views.
- I used PowerShell account states, Security events and client messages to distinguish lockout, forgotten password and account disablement. A reporter name alone was insufficient to identify the account I should change.
- I checked **Resolution**, **Status**, and SLA indicators independently. They answer different questions, especially when a calendar excludes after-hours work or a customer reply leaves a ticket waiting.

## Supporting documentation

- [Service desk configuration, workflows and SLA settings](Service-Desk-Configuration.md)
- [Verification report](Verification-Report.md)
- [Performance report and case breakdown](Performance-Report.md)
- [Troubleshooting Jira resolution options](../Knowledge-Base/KB-013-Troubleshooting-Jira-Resolution-Options.md)
- [Authorised AD password reset](../Knowledge-Base/KB-014-Authorised-AD-Password-Reset.md) · [Restoring disabled AD accounts](../Knowledge-Base/KB-015-Restoring-Disabled-AD-Accounts.md) · [Unlocking AD accounts](../Knowledge-Base/KB-007-Unlocking-AD-Accounts.md)
- [Building Jira queues using JQL](../Knowledge-Base/KB-016-Configuring-Jira-Queues-with-JQL.md)
