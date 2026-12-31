# Part 9 — Service desk performance

These are Jira snapshots from four simulated home-lab cases. The queue and two reports have different scopes. I recorded each window independently.

| View | Window | Verified result | Evidence |
| --- | --- | --- | --- |
| Created vs Resolved | Past 48 hours | 4 created, 4 resolved | [Jira report](Screenshots/09-65-created-vs-resolved-48-hours.png) |
| SLA met vs breached | Past 7 days | 4 met, 0 breached | [Jira report](Screenshots/09-66-sla-met-vs-breached-7-days.png) |
| SLA success rate | Derived from the past-seven-days report | 4 ÷ (4 + 0) = 100% for that report's four counted results. A separate success rate report and the exact SLA series filters are not evidenced. | [Report counts](Screenshots/09-66-sla-met-vs-breached-7-days.png) |
| Time to resolution | Individual ticket SLA view | NISD-1 has a completed indicator against the 16h target after the change to Low. No separate duration chart, mean or median was supplied. | [NISD-1 closed SLA view](Screenshots/09-37-nisd-1-closed-sla-and-internal-note.png) |
| Incidents by priority | Four cases shown in final queue | 2 Medium incidents. A dedicated incidents-by-priority chart was not supplied. | [Final queue](Screenshots/09-64-resolved-tickets-final-queue.png) · [NISD-2 agent view](Screenshots/09-40-nisd-2-reporter-clarification.png) · [NISD-4 agent view](Screenshots/09-63-nisd-4-closed-customer-confirmation.png) |

![Jira Created vs Resolved report shows four created and four resolved in the past 48 hours](Screenshots/09-65-created-vs-resolved-48-hours.png)

*The two totals share the 48-hour window. The rightmost points group activity by time, so individual plot values differ from the totals.*

![Jira SLA met vs breached report shows four met and zero breached in the past seven days](Screenshots/09-66-sla-met-vs-breached-7-days.png)

*The four counted results are specific to this report. One ticket can have separate first-response, resolution and closure SLA indicators.*

## Case breakdown

| Ticket | Classification | Final priority | Status / Resolution |
| --- | --- | --- | --- |
| [NISD-1](../Support-Tickets/NISD-1-Service-Desk-Validation.md) | Service request · General IT Support validation | Low | Closed / Done |
| [NISD-2](../Support-Tickets/NISD-2-Active-Directory-Account-Lockout.md) | Incident · Account lockout | Medium | Closed / Fixed |
| [NISD-3](../Support-Tickets/NISD-3-Domain-Password-Reset.md) | Service request · Password Reset | Medium | Closed / Done |
| [NISD-4](../Support-Tickets/NISD-4-Disabled-Employee-Account.md) | Incident · Account disabled | Medium | Closed / Fixed |

[Final resolved queue with all four cases](Screenshots/09-64-resolved-tickets-final-queue.png)

## Interpret the results

Some exercises ran after the 09:00–17:00 Darwin business hours. For example, the portal shows NISD-1 raised at 19:52 and the first public reply at 19:58. A working-hours SLA can record no business time during an after-hours interval even though real time elapsed. The named Northstar calendar is shown separately from the goal rows that still name Sample 9-5 Calendar, and the captures do not establish final calendar assignment per goal. [Portal intake](Screenshots/09-27-nisd-1-portal-submission.png) · [Portal reply](Screenshots/09-31-nisd-1-customer-visible-activity.png) · [SLA configuration](Service-Desk-Configuration.md#sla-goals-events-and-calendar)

The useful result is that Jira counted the lab work as resolved and reported SLA outcomes for its configured report series. With four simulated cases and no per-cycle duration export, these figures do not establish a service benchmark.

[Part 9 walkthrough](README.md) · [Verification report](Verification-Report.md)
