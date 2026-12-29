# KB-007 — Unlocking AD Accounts

Use this procedure when a domain user reports repeated sign-in failures and a lockout message. The Part 5 lab confirmed the lockout in ADUC and captured a desktop after the retry. [Account lockout incident](../Support-Tickets/INC-004-Account-Lockout.md)

## Reference procedure

1. Confirm the user's identity and the exact domain account. Record the error, affected workstation, and approximate time. Ask the user to pause repeated attempts.
2. In **Active Directory Users and Computers**, open the user's **Properties → Account**. Check for the current lockout message. If the cause is unclear or the lockout recurs, check the DC's **Security** log for **Event ID 4740** if auditing recorded it. Match the account and time, and use **Caller Computer Name** as an investigation lead. [Microsoft Learn — Event 4740](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4740)
3. With delegated permission, select **Unlock account**, apply the change, and reopen or refresh the account properties to check the lockout state. Investigate stored credentials on the reported source computer if the account locks again.
4. Ask the user to make one controlled retry from a domain-connected workstation. Record whether the desktop loads under the intended domain account. Use **Pending validation** if access after the unlock has yet to be demonstrated.
