# KB-009 — Managing Account Expiration

Use this procedure to check why a domain account is reported as expired. **Account expiration** is the account's allowed end date. **Password expiration** is when the current password must be changed under the applicable policy. Changing the account end date does not change the password's expiration.

## Reference procedure

1. In **Active Directory Users and Computers**, open the user and select **Properties → Account**. Under **Account expires**, record **Never** or the configured **End of** date. Check the date against the domain controller's clock.
2. If an extension is authorized, set the approved end date or **Never** as appropriate, apply the change, and reopen the Account tab to confirm it.
3. Run `net user <username> /domain`, substituting the user's domain logon name. Check **Account expires** and **Password expires** separately. Retest from a domain-connected workstation using the affected account.

In Part 5, I entered a past account end date, saw an account-expired denial, and selected **Never**. The captured `net user marc /domain` output showed **Account expires** as **Never** and a separate password expiry date. [Account query](../P5_Group%20Policy%20and%20Account%20Troubleshooting/Screenshots/26-net-user-marc-domain-account-state.png) · [Part 5 case study](../P5_Group%20Policy%20and%20Account%20Troubleshooting/README.md)
