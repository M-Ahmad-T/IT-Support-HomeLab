# KB-014 — Authorised Active Directory password reset

Use this procedure for a verified domain user who has forgotten their password. You need the domain account, a trusted way to verify and contact the affected user, delegated reset permissions, and access to ADUC or the Active Directory PowerShell module.

## Reference procedure

1. Verify the affected user's identity through an approved channel, especially when someone else raised the request. Confirm the domain, username and workstation. Check whether the account is enabled, locked out or expired before deciding if a reset is the appropriate action. [Get-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-aduser) · [Sign-in troubleshooting](KB-008-Troubleshooting-Login-Failures.md)
2. In ADUC, right-click the verified user and select **Reset Password**. Set a temporary password consistent with the relevant policy and select **User must change password at next logon** when appropriate. Deliver the temporary password through the approved secure channel to the affected user. Keep it out of tickets, email threads and screenshots. [Microsoft Learn — manage AD user accounts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage-user-accounts-in-windows-server)
3. Check `pwdLastSet`. A value of `0` with password expiry enabled indicates that the user must change the password at the next logon. Ask the user to sign in while connected to the domain and complete the change. Check the new `PasswordLastSet`, and confirm that the desktop loads under the intended domain identity. [Microsoft Learn — change at next logon](https://learn.microsoft.com/en-us/windows/win32/adsi/user-must-change-password-at-next-logon)
4. Where auditing recorded the operations, correlate **4724** for an attempted administrative reset and **4723** for an attempted password change by the user. Check the target account and audit outcome. [Microsoft Learn — 4724](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4724) · [Microsoft Learn — 4723](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4723)

The Northstar lab captured the reset confirmation, forced-change prompt, client acceptance and updated timestamp. [NISD-3 case study](../Support-Tickets/NISD-3-Domain-Password-Reset.md)
