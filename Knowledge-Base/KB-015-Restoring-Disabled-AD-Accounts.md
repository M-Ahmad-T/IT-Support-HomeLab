# KB-015 — Investigating and restoring a disabled Active Directory account

Use this procedure when Windows reports that a domain account has been disabled. You need the exact account identity, access to read AD and relevant Security logs, and delegated enable permissions if restoration is authorised.

## Reference procedure

1. Confirm the exact Windows error, affected account and device. Check the domain user in ADUC or query the domain controller with the Active Directory module. An account can be disabled, locked, expired or subject to a password change requirement. Record the observed flags separately. [Get-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-aduser) · [Sign-in troubleshooting guide](KB-008-Troubleshooting-Login-Failures.md)
2. Review **Security** in Event Viewer for Event **4725**, if recorded. Match the **Target Account** to the user and record the **Subject**, logging computer and time. Find the business reason in the associated access or offboarding record, and obtain approval through the applicable identity or management process before enabling the account. [Microsoft Learn — Event 4725](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4725)
3. Once authorised, select **Enable Account** in ADUC. Reread the directory state and confirm **Enabled = True**. If Event **4722** was recorded, match its subject and target. Ask the user to retry sign-in while connected to the domain and record the result under the intended domain identity. [Microsoft Learn — manage AD user accounts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage-user-accounts-in-windows-server) · [Microsoft Learn — Event 4722](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4722)

The Northstar simulation captured the Windows denial, Event 4725, both AD account states and the reporter's confirmation of restored access. The approval itself, Event 4722 and a separate workstation readback were not captured. [NISD-4 case study](../Support-Tickets/NISD-4-Disabled-Employee-Account.md)
