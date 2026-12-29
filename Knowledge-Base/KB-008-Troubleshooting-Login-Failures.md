# KB-008 — Troubleshooting Login Failures

Capture the exact Windows message, confirm the workstation can reach a domain controller, and verify whether the user selected a local or domain account. For example, `DESKTOP01\Kevin` and `NORTHSTAR\Marc` are different sign-in contexts in this lab. [Part 5 case study](../P5_Group%20Policy%20and%20Account%20Troubleshooting/README.md)

## Reference decision guide

![Decision flow from checking DC connectivity and account state through retesting or escalating](Flowchart-Troubleshooting%20common%20issues.png)

*The flowchart shows which account and connectivity checks to make before changing settings and retesting.*

| Reported symptom | Check | Action and verification |
| --- | --- | --- |
| Account disabled | In ADUC, check the user state or whether the context menu offers **Enable Account**. | Confirm authorization to re-enable, then check the account state and retest sign-in. |
| Account locked out | Check **Properties → Account** for a current lockout and review recent failed attempts. | Use the [unlock runbook](KB-007-Unlocking-AD-Accounts.md), then verify a fresh sign-in. |
| Account expired | Check **Account expires** and compare the end date with the DC's date. | Apply the authorized end date and verify the account state before retesting. [Expiration runbook](KB-009-Managing-Account-Expiration.md) |
| Sign-in time restricted | Check **Properties → Account → Logon Hours** against the current day, time, and time zone. | Correct the approved schedule if needed and retry inside an allowed window. |
| Password expired or change required | Check the password-expiry status and password-change flags. | Follow the approved password change or reset process, then retry. |

### Cached sign-in and user profiles

A domain-joined workstation may let a previously signed-in user reach the desktop using cached sign-in information when a DC is unavailable. Restore domain connectivity before treating the retest as proof of a current AD account change. [Microsoft Learn — Cached domain logon](https://learn.microsoft.com/en-us/troubleshoot/windows-server/user-profiles-and-logon/cached-domain-logon-information)

Treat local profile deletion as a separate workstation repair. It affects local profile data and does not change the AD account state. Part 5 captured the Delete option for Marc's profile. Deletion and any effect on cached sign-in were unverified.
