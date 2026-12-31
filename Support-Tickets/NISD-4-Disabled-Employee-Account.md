# NISD-4 — Disabled employee account

| Item | Case details |
| --- | --- |
| Request type | Account and Login Issue · Incident |
| Reporter and affected account | James Wilson on behalf of `NORTHSTAR\Kevin`, IT |
| Workstation | Desktop01 |
| Priority and business impact | Medium · Unable to work |
| Final state | **Closed** · Resolution **Fixed** |

## Investigation and authorisation

I staged a disabled-account scenario in the lab. Windows displayed the disabled-account message for Kevin. The Jira intake named Kevin and Desktop01 and recorded that the employee could not work. The scenario treated the disablement as an administrative error. The Security log establishes the action and its requesting account. The event has no business reason field. [Windows denial](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-57-nisd-4-windows-disabled-account-denial.png) · [Portal request](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-58-nisd-4-disabled-account-request.png) · [Security event](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-60-nisd-4-event-4725.png)

On the domain controller, PowerShell reported **Enabled = False**, **LockedOut = False** and **PasswordExpired = False**. This distinguished disabled access from the lockout in NISD-2. `whenChanged` was a supporting directory timestamp. The actual disable action was recorded separately as Security Event **4725** (Audit Success) on `DC-01.northstar.com`, with subject `NORTHSTAR\Administrator` and target `NORTHSTAR\Kevin`. [PowerShell findings](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-59-nisd-4-powershell-account-disabled.png) · [Event 4725](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-60-nisd-4-event-4725.png)

```powershell
Get-ADUser -Identity Kevin -Properties LockedOut, PasswordExpired, AccountExpirationDate, LastLogonDate, whenChanged |
    Select-Object Name, SamAccountName, Enabled, LockedOut, PasswordExpired, AccountExpirationDate, LastLogonDate, whenChanged
```

I used **Pending** while the simulated case awaited confirmation of employment status and approval to reactivate. The role-play continued on that basis. The screenshots contain the waiting note and the later communication referring to authorisation checks. A separate approval message or real management authorisation was not captured. [Pending internal notes](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-61-nisd-4-pending-manager-confirmation.png) · [Customer exchange](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-63-nisd-4-closed-customer-confirmation.png)

## Reactivation and validation

I selected **Enable Account** in ADUC and checked the account again. The subsequent query displayed **Enabled = True**, **LockedOut = False** and **PasswordExpired = False**. No Event **4722** capture was supplied for the reactivation. [Directory readback](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-62-nisd-4-powershell-account-enabled.png) · [Microsoft Learn — Event 4722](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4722)

I updated the reporter that access was restored and the existing password was unchanged. James confirmed that Kevin could access the workstation again. This is the captured simulated customer confirmation. A separate post-reactivation client desktop or session identity capture was unavailable. Jira showed **Closed / Fixed** and the completed **1h** first-response indicator. The **8h** resolution indicator still showed paused in the closed-ticket view. [Posted recovery exchange and status](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-63-nisd-4-closed-customer-confirmation.png) · [Final queue](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-64-resolved-tickets-final-queue.png)

Check why an account was disabled and obtain the appropriate authorisation before restoring it. The audit event identifies the actor, while the support record should establish the reason and approval. [Disabled account runbook](../Knowledge-Base/KB-015-Restoring-Disabled-AD-Accounts.md) · [Part 9 walkthrough](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/README.md)
