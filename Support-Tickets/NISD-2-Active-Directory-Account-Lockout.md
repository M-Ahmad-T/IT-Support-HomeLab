# NISD-2 — Active Directory account lockout

| Item | Case details |
| --- | --- |
| Request type | Account and Login Issue · Incident |
| Reporter | James Wilson, reporting on behalf of Kevin |
| Affected account and device | `NORTHSTAR\Kevin`, IT · `DESKTOP01` |
| Priority and business impact | Medium · Unable to work |
| Final state | **Closed** · Resolution **Fixed** |

## Intake and identity verification

Windows reported that Kevin's account was locked out. I put the issue in **Pending** while clarifying why the request named Kevin in its username field but was signed by James from Finance. James confirmed that he was reporting on behalf of Kevin in IT and that the workstation was Desktop01. I documented a simulated independent identity check with the affected employee using a trusted contact method before account recovery. [Windows error](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-38-nisd-2-windows-lockout.png) · [Submitted request](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-39-nisd-2-lockout-request.png) · [Reporter clarification](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-40-nisd-2-reporter-clarification.png) · [Saved internal notes](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-43-nisd-2-saved-investigation-notes.png)

## Diagnosis on DC-01

In ADUC, Kevin's **Account** tab reported a lockout and showed the `NORTHSTAR` logon context. I queried the directory again by exact account name after locating the Kevin object. [ADUC unlock dialog](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-44-nisd-2-aduc-unlock-selected.png) · [PowerShell before recovery](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-41-nisd-2-powershell-before-unlock.png)

```powershell
Get-ADUser -Identity Kevin -Properties LockedOut, BadLogonCount, LastBadPasswordAttempt, PasswordExpired, AccountExpirationDate |
    Select-Object Name, SamAccountName, Enabled, LockedOut, BadLogonCount, LastBadPasswordAttempt, PasswordExpired, AccountExpirationDate
```

| Property | Before unlock | What it established |
| --- | --- | --- |
| Enabled | True | The domain account was enabled. |
| LockedOut | True | The account was in a lockout state. |
| BadLogonCount | 3 | The queried DC reported three bad logons in the account counter. |
| PasswordExpired | False | The query did not flag password expiry. |
| LastBadPasswordAttempt | 31 Dec 2026, 05:14:29 as displayed by the DC | The time matched the lockout event displayed on that DC. |
| AccountExpirationDate | Blank | No account expiry date was returned. |

![Event Viewer shows Security Event 4740 for Kevin and caller DESKTOP01](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-42-nisd-2-event-4740.png)

*Security Event 4740 on DC-01 records the lockout of NORTHSTAR\Kevin and names DESKTOP01 as the caller computer.*

The lockout explains the denial. The event and account counter identify the account, caller computer and matching time. The reason for the failed authentications was not established. [Microsoft Learn — Event 4740](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4740)

## Recovery and validation

After the simulated identity check, I selected **Unlock account** in ADUC. The repeated PowerShell query returned `Enabled = True`, `LockedOut = False` and `BadLogonCount = 0`. On the Windows 11 client, `whoami` returned `northstar\kevin` in the restored session. The client output confirms the domain identity. A separate authentication event for that sign-in was not captured. [Unlock selection](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-44-nisd-2-aduc-unlock-selected.png) · [Directory readback](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-45-nisd-2-powershell-after-unlock.png) · [Client identity](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-46-nisd-2-domain-session.png)

I posted the recovery update, and James confirmed on Kevin's behalf that he could resume work. Jira showed **Completed** with **Fixed**, and the final queue shows **Closed** with **Fixed**. The **Time to first response** indicator showed a completed 1h target. The completed-view capture still showed a paused indicator against the 8h resolution target, so this case has no independent completed resolution SLA indicator. [Customer exchange](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-47-nisd-2-completed-and-customer-reply.png) · [Final queue](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-64-resolved-tickets-final-queue.png)

In Part 5 I confirmed Marc's lockout and captured the desktop after retrying. This case added a reporter-versus-user check, an Event 4740 correlation, before-and-after PowerShell and client identity evidence, and ticket communication through closure. [Part 5 walkthrough](../P5_Group%20Policy%20and%20Account%20Troubleshooting/README.md) · [INC-004](INC-004-Account-Lockout.md) · [Unlocking AD accounts](../Knowledge-Base/KB-007-Unlocking-AD-Accounts.md)
