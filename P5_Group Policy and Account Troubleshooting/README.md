# Part 5 — Group Policy and Account Troubleshooting

## Objective

I treated four sign-in failures as simulated helpdesk cases in my Active Directory home lab. I compared the messages on the Windows workstation with Marc's account settings on the domain controller, then recorded the policy changes and the recovery evidence.

## Lab environment

| Item | Lab environment |
| --- | --- |
| Domain controller | `DC-01`, Windows Server 2022 in Oracle VirtualBox |
| Workstation | `Desktop01.northstar.com`, Windows 11 Pro, version 26H2 as displayed in Settings |
| AD domain | `northstar.com` (sign-in domain `NORTHSTAR`) |
| Test identities | `NORTHSTAR\Marc` for domain sign-in and `DESKTOP01\Kevin` for local workstation administration |
| Tools | Active Directory Users and Computers (ADUC), Group Policy Management Console (GPMC), and Command Prompt |

## Investigation and observed results

### 1. Disabled account

In ADUC, I opened Marc's context menu and selected **Disable Account**. AD confirmed the change. When I tried Marc's domain sign-in on Desktop01, Windows explicitly reported that the account was disabled.

- The [Disable Account menu](Screenshots/01-aduc-disable-account-menu.png) shows the action available for Marc. The [AD confirmation](Screenshots/02-aduc-account-disabled.png) shows that the account was disabled.
- The [User Profiles dialog](Screenshots/05-workstation-marc-profile-delete-option.png) shows Marc's local profile selected with **Delete** available. I reviewed the profile while signed in to the workstation as local Kevin. Profile removal and any effect on cached sign-in remain unverified.

![Windows sign-in reports the account is disabled](Screenshots/07-workstation-disabled-account-denial.png)

*Windows denied the workstation sign-in and identified the disabled account as the reason.*

### 2. Logon hours

I opened **Marc → Properties → Account → Logon Hours** and selected **Logon Denied** for the full weekly grid. I then re-enabled Marc's account so I could test the hours restriction. Windows denied the next captured sign-in because of time restrictions. The re-enable confirmation proves the disabled flag was cleared. An isolated successful retest with only that flag changed is unverified.

- The [denied-hours selection](Screenshots/08-aduc-logon-hours-denied-selection.png) shows all seven days marked denied. The [Enable Account menu](Screenshots/09-aduc-enable-account-menu.png) and [AD confirmation](Screenshots/10-aduc-account-enabled.png) show the action and confirmed account state.
- The [permitted-hours selection](Screenshots/13-aduc-logon-hours-permitted-selection.png) shows all seven days switched back to allowed. The later domain account query reports **Logon hours allowed** as **All**. I captured no separate successful retest between restoring the hours and testing expiration.

![Windows sign-in reports account time restrictions](Screenshots/11-workstation-logon-hours-denial.png)

*Windows blocked a sign-in because of the account's allowed hours. A separate sign-in prompt was captured later. The outcome of that later attempt remains unverified.*

### 3. Account expiration

On Marc's **Account** tab, I selected **End of** and entered **20 December 2026**, earlier than the date shown by the domain controller. The workstation then displayed an account-expired message. I selected **Never** to remove the account end date. A later `net user marc /domain` query confirmed **Account expires** was **Never**, while **Password expires** still showed a date.

- The [past end date](Screenshots/14-aduc-past-account-expiration-date.png) shows the entered date. The [Never selection](Screenshots/17-aduc-account-expiration-never-selection.png) shows the correction. The [domain account query](Screenshots/26-net-user-marc-domain-account-state.png) confirms the saved result.
- The [pre-lockout Welcome screen](Screenshots/28-marc-pre-lockout-welcome-screen.png) shows Marc's sign-in proceeding after those corrections. This was a combined recovery check. That capture ends before the desktop loads.

![Windows sign-in reports that the user's account has expired](Screenshots/16-workstation-account-expired-denial.png)

*Windows identified account expiration as the reason for the denial.*

### 4. Review and change the domain policy

I opened [Group Policy Management from Server Manager](Screenshots/18-server-manager-group-policy-management-menu.png) and edited the [Default Domain Policy](Screenshots/19-default-domain-policy-scope-and-edit-menu.png). GPMC showed it linked at the root of `northstar.com` with **Link Enabled** set to **Yes**. The [scope and link menu](Screenshots/25-default-domain-policy-link-enforcement-menu.png) showed **Authenticated Users** under security filtering and **Enforced** set to **No** when captured. Whether I later changed enforcement is unverified.

I used **Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies**. The [password-age dialog](Screenshots/21-maximum-password-age-entry.png), [threshold dialog](Screenshots/23-lockout-threshold-entry.png), and [duration dialog](Screenshots/24-lockout-duration-entry.png) show the values I entered. The GPMC Settings tab later displayed the saved values below. These are values from my lab screenshots. No video-sourced values are included.

| Setting | Lab value observed | Evidence |
| --- | --- | --- |
| Enforce password history | 24 passwords remembered | [Password Policy settings](Screenshots/32-gpmc-password-policy-settings.png) |
| Maximum password age | 42 days before editing, 90 days afterward | [Before](Screenshots/20-password-policy-before-edit.png), [saved settings](Screenshots/32-gpmc-password-policy-settings.png) |
| Minimum password age | 1 day | [Password Policy settings](Screenshots/32-gpmc-password-policy-settings.png) |
| Minimum password length | 7 characters | [Password Policy settings](Screenshots/32-gpmc-password-policy-settings.png) |
| Minimum password length audit | Not Defined in the initial editor view | [Initial settings](Screenshots/20-password-policy-before-edit.png) |
| Password must meet complexity requirements | Enabled | [Password Policy settings](Screenshots/32-gpmc-password-policy-settings.png) |
| Relax minimum password length limits | Not Defined in the initial editor view | [Initial settings](Screenshots/20-password-policy-before-edit.png) |
| Store passwords using reversible encryption | Disabled | [Password Policy settings](Screenshots/32-gpmc-password-policy-settings.png) |
| Account lockout threshold | 0 invalid attempts before editing, 3 afterward | [Before](Screenshots/22-lockout-policy-before-edit.png), [saved settings](Screenshots/33-gpmc-lockout-policy-settings.png) |
| Account lockout duration | Not Defined before editing, 360 minutes afterward | [Before](Screenshots/22-lockout-policy-before-edit.png), [saved settings](Screenshots/33-gpmc-lockout-policy-settings.png) |
| Reset account lockout counter after | Not Defined before editing, 30 minutes afterward | [Before](Screenshots/22-lockout-policy-before-edit.png), [saved settings](Screenshots/33-gpmc-lockout-policy-settings.png) |

The [account query](Screenshots/26-net-user-marc-domain-account-state.png) also showed **Account active** as **Yes** and listed password dates 90 days apart, from 27 December 2026 to 27 March 2027. That result is consistent with the new maximum age for Marc at the time of the query. It leaves other users' effective settings unverified.

I ran [`gpresult` without arguments](Screenshots/29-gpresult-command-help.png) and got command help. The [GPMC Settings tab warning](Screenshots/30-gpmc-settings-content-blocked.png) shows that Enhanced Security Configuration blocked the embedded report view. The [Trusted sites dialog](Screenshots/31-gpmc-trusted-sites-add-dialog.png) shows the entry offered for addition. Whether I saved that entry remains unverified. The subsequent [password settings](Screenshots/32-gpmc-password-policy-settings.png) and [lockout settings](Screenshots/33-gpmc-lockout-policy-settings.png) show that the GPMC view loaded. A Resultant Set of Policy summary and HTML export are unverified.

### 5. Diagnose and clear a lockout

I tested a failed sign-in on Desktop01. Windows first reported an [incorrect password](Screenshots/34-workstation-incorrect-password-message.png), then displayed the lockout message. The configured threshold was three invalid attempts. The captures establish that a lockout occurred. The exact attempt count remains unverified.

![Windows sign-in reports that Marc's account is locked out](Screenshots/35-workstation-account-lockout-denial.png)

*The client identified the lockout as the reason Marc could no longer sign in.*

In ADUC, [Marc's Account tab](Screenshots/36-aduc-confirms-marc-locked-out.png) reported that the user was currently locked out on the domain controller. I selected [Unlock account](Screenshots/37-aduc-unlock-account-selected.png), then retried Marc's sign-in on Desktop01. The unlock selection is visible before the dialog closes. The retry is followed by a loaded desktop in the capture sequence.

![Windows desktop loaded after the lockout retest](Screenshots/39-workstation-desktop-after-unlock-retest.png)

*The desktop loaded after the retry on Marc's sign-in screen. The sequence supports successful workstation access. An independent session identity check and a DC-side event record were outside the capture.*

## Lessons learned

- Start with the exact sign-in message, then confirm the corresponding account state in ADUC.
- Account expiration and password expiration appear as separate values in the domain account query. The same check can confirm whether permitted hours were restored.
- The GPMC Settings tab shows saved GPO values. A workstation retest or a query for the effective policy answers a different question.
- A stored workstation profile is separate from domain account state. Confirm DC reachability when testing whether an account change restored access.

## Evidence gaps

The captures leave profile deletion, isolated recovery retests for the earlier restrictions, the exact failed-attempt count, and a post-unlock AD state readback unverified. There is no captured Event ID 4740, PowerShell output, `gpresult /r` result, HTML export, or independent confirmation that the DC authenticated the final retry. The reference video and its settings were unavailable for comparison.

Seven originals are retained in the screenshot folder and excluded from Git and the published evidence. Review these filenames locally:

`03-local-kevin-sign-in-prompt.png`, `04-workstation-domain-name-and-device-details.png`, `06-marc-disabled-test-sign-in-prompt.png`, `12-marc-logon-hours-sign-in-prompt.png`, `15-marc-expiration-test-sign-in-prompt.png`, `27-marc-pre-lockout-sign-in-prompt.png`, and `38-marc-post-unlock-sign-in-prompt.png`.

## Lab resources

- [INC-004 — Account Lockout](../Support-Tickets/INC-004-Account-Lockout.md)
- [KB-007 — Unlocking AD Accounts](../Knowledge-Base/KB-007-Unlocking-AD-Accounts.md)
- [KB-008 — Troubleshooting Login Failures](../Knowledge-Base/KB-008-Troubleshooting-Login-Failures.md)
- [KB-009 — Managing Account Expiration](../Knowledge-Base/KB-009-Managing-Account-Expiration.md)
- [KB-010 — Configuring Password Policies](../Knowledge-Base/KB-010-Configuring-Password-Policies.md)
- [KB-011 — Generating Group Policy Reports](../Knowledge-Base/KB-011-Generating-Group-Policy-Reports.md)
