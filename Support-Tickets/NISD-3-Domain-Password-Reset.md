# NISD-3 — Domain password reset

| Item | Case details |
| --- | --- |
| Request type | Password Reset · Service request |
| Reporter | James Wilson, on behalf of Kevin |
| Affected account and device | `NORTHSTAR\Kevin`, IT · Desktop01 |
| Priority and impact | Medium · Kevin reported being unable to sign in after forgetting his domain password. |
| Final state | **Closed** · Resolution **Done** |

## Assessment and reset

The portal request used **Forgotten password** as the Reset Reason. The acknowledgement draft planned direct contact with Kevin through an approved channel. Identity verification was simulated in this exercise. An independently recorded contact or identity verification result was not captured. [Customer request](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-48-nisd-3-password-reset-request.png)

On DC-01 I queried Kevin's domain account before the reset. It was enabled, unlocked and not flagged as password-expired. **PasswordLastSet** showed 27 Dec 2026 at 22:38:07 on the server. [Before reset](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-49-nisd-3-powershell-before-reset.png)

```powershell
Get-ADUser -Identity Kevin -Properties LockedOut, PasswordLastSet, PasswordExpired, PasswordNeverExpires |
    Select-Object Name, Enabled, LockedOut, PasswordLastSet, PasswordExpired, PasswordNeverExpires
```

I used **Reset Password** in ADUC and selected **User must change password at next logon**. ADUC confirmed the reset. I checked the raw `pwdLastSet` attribute and it returned `0` after the reset. In this context, that value flags the required password change. [Reset option, password fields redacted](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-50-nisd-3-next-logon-change-selected.png) · [ADUC confirmation](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-51-nisd-3-aduc-reset-confirmed.png) · [Raw attribute after reset](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-52-nisd-3-pwdlastset-zero.png) · [Microsoft Learn — change at next logon](https://learn.microsoft.com/en-us/windows/win32/adsi/user-must-change-password-at-next-logon)

```powershell
Get-ADUser -Identity Kevin -Properties pwdLastSet, PasswordNeverExpires |
    Select-Object Name, pwdLastSet, PasswordNeverExpires
```

## Verification and communication

![Windows says Kevin must change the password before signing in](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-53-nisd-3-client-password-change-required.png)

*Windows required the password change on the client. The next capture shows Windows accepted Kevin's new password.*

The client displayed the password-change confirmation. A subsequent PowerShell query showed **PasswordLastSet** updated to 31 Dec 2026 at 05:56:24 on the server, with the account enabled, unlocked and not flagged expired. The Jira resolution message says workstation access was verified as part of the simulation. A separate post-change desktop or `whoami` capture was not supplied for this case. [Client confirmation](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-54-nisd-3-client-password-change-confirmed.png) · [After change](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-55-nisd-3-powershell-passwordlastset.png) · [Resolution reply draft](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-56-nisd-3-resolution-reply-draft.png)

I kept passwords out of the portfolio evidence. In a support workflow, share temporary credentials only through the approved channel with the verified affected user, separate from the ticket and its reporter updates. The actual handoff method was not captured. Event **4724** is an attempt to reset another account's password and Event **4723** is an attempt by a user to change a password. Neither audit event was supplied for NISD-3. [Microsoft Learn — Event 4724](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4724) · [Microsoft Learn — Event 4723](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4723)

The Jira resolution screen shows a completed first-response indicator against **1h** and an **8h** resolution target without a completed indicator in that capture. The final queue verifies **Closed / Done**. [Resolution view](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-56-nisd-3-resolution-reply-draft.png) · [Final queue](../P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Screenshots/09-64-resolved-tickets-final-queue.png) · [Password reset runbook](../Knowledge-Base/KB-014-Authorised-AD-Password-Reset.md)
