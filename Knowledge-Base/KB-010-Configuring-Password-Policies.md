# KB-010 — Configuring Password Policies

Use Group Policy Management to review the domain's password and account lockout configuration. In Part 5, I edited the **Default Domain Policy** linked to `northstar.com`. The lab's settings and observed test results are recorded separately. [Part 5 policy evidence](../P5_Group%20Policy%20and%20Account%20Troubleshooting/README.md#4-review-and-change-the-domain-policy)

## Reference procedure

1. Open **Group Policy Management** with permission to edit the intended GPO. Confirm its domain link and scope. Record the prior settings and use approved values for the environment.
2. Edit the domain-linked GPO and go to **Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies**. Review **Password Policy** and **Account Lockout Policy**.

| Setting | What it controls |
| --- | --- |
| Password history | How many recent passwords the account cannot reuse |
| Maximum and minimum password age | When a password expires and how soon it may be changed again |
| Minimum password length | The minimum number of characters |
| Minimum password length audit | The length threshold used for auditing, without enforcing that threshold |
| Relax minimum password length limits | Whether the policy can define a minimum length above the legacy limit |
| Password complexity | Whether Windows applies its password complexity requirements |
| Reversible encryption | Whether passwords can be stored in a form that can be decrypted |
| Account lockout threshold | How many failed sign-in attempts trigger a lockout. A threshold of zero disables threshold-based lockout. |
| Account lockout duration | How long the lockout lasts before automatic release. A duration of zero requires an administrator to unlock the account. |
| Reset account lockout counter after | How long without another failed sign-in before the failed-attempt counter resets |

## Verify effective policy

- Reopen the GPO's **Settings** tab to confirm the saved configuration. Query the domain policy with `Get-ADDefaultDomainPasswordPolicy` in the Active Directory PowerShell module. If fine-grained policies are in use, check the target user using `Get-ADUserResultantPasswordPolicy -Identity <username>`. If no fine-grained result applies, compare with the default domain policy. [Microsoft Learn — Default domain policy](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-addefaultdomainpasswordpolicy) · [Microsoft Learn — Resultant user password policy](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-aduserresultantpasswordpolicy)
- In a controlled lab with a designated test account, verify the expected behaviour and document the recovery. These PowerShell checks are reference guidance. Part 5 captured the GPMC settings, Marc's `net user` output, and the workstation lockout and retest.
