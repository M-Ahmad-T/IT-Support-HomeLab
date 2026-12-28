# Part 3 — Active Directory User Management

I installed VirtualBox Guest Additions on my Windows Server 2022 VM, configured a shared folder to make host files available in the guest, and created two user accounts in my `northstar.com` home lab. I checked both users in Active Directory Users and Computers (ADUC) and queried Marc's account from Command Prompt.

## Lab environment

| Setting | Lab value |
| --- | --- |
| VirtualBox VM | `Server 2022` running Windows Server 2022 |
| Domain controller | `DC-01` |
| DNS domain | `northstar.com` |
| NetBIOS domain | `NORTHSTAR` |
| VirtualBox Guest Additions | 7.2.24 (amd64) |
| Host folder and guest drive | `Downloads\helpdesk lab` → `helpdesk_lab` (Z:) |

[Part 2 — Active Directory Deployment](../P2_Active%20Directory%20Deployment/README.md) covers the domain controller setup.

## Configuration and verification

### 1. Install VirtualBox Guest Additions

In the guest, I opened the mounted **VirtualBox Guest Additions** CD drive (D:) in File Explorer and ran `VBoxWindowsAdditions-amd64`. I continued through **Choose Components** and reached the installer completion page with **Reboot now** selected. The working shared drive in the next step verified that the Guest Additions shared-folder feature was available.

- The [Guest Additions CD](Screenshots/01-guest-additions-cd-installer.png) shows the amd64 installer selected in File Explorer.
- The [component selection page](Screenshots/02-guest-additions-setup-components.png) identifies the installer as Guest Additions 7.2.24.

![Guest Additions setup completion page with Reboot now selected](Screenshots/03-guest-additions-restart-prompt.png)

*Setup reached its completion page and requested a restart. The restart remains unverified.*

### 2. Configure and verify host-to-guest file sharing

I opened **Settings → Shared Folders** for `Server 2022`, chose **Add Share**, and selected the host's `helpdesk lab` folder. I entered `helpdesk_lab` as the share name. The dialog shows **Auto-mount** and **Make Global** selected, **Read-only** cleared, and the mount point left blank.

- The [Shared Folders settings](Screenshots/04-virtualbox-shared-folder-settings.png) show the empty share list before setup.
- The [Add Share dialog](Screenshots/05-virtualbox-add-share-dialog.png) shows the fields before I chose the host folder.

![Add Share dialog showing helpdesk_lab with Auto-mount and Make Global selected](Screenshots/06-helpdesk-lab-share-options.png)

*The dialog shows the requested share options before saving. The guest drive below verifies the mapping.*

![File Explorer showing the helpdesk_lab shared folder mapped as drive Z](Screenshots/07-guest-shared-drive-mapped.png)

*The guest listed `helpdesk_lab` on `\\VBoxSvr` as drive `Z:`.*

I opened `Z:` and checked it against the host folder. Both views first showed zero items. After I added a PNG to the host folder, the same file appeared in the guest. Guest-side writes and persistence across a later restart remain unverified. The two side-by-side captures are pending privacy review.

### 3. Create and confirm the Marc account

I opened **Server Manager → Tools → Active Directory Users and Computers**, expanded `northstar.com`, and used **Users → New → User**. I entered `Marc` in the first-name and full-name fields and used `Marc` for the logon name. I entered and confirmed the initial password in the wizard and checked that the resulting object appeared in the **Users** container.

- The [Server Manager Tools menu](Screenshots/10-server-manager-aduc-menu.png) shows where I opened ADUC.
- The [New User menu](Screenshots/11-aduc-new-user-menu.png) shows the **User** option under the domain's **Users** container.
- The [Marc creation wizard](Screenshots/12-marc-new-user-logon-names.png) shows the full name `Marc`, the user principal name (UPN) `Marc@northstar.com`, and the pre-Windows 2000 logon name `NORTHSTAR\Marc`.

![Active Directory Users and Computers listing Marc as a User](Screenshots/14-marc-user-created.png)

*ADUC lists `Marc` with type **User** after the wizard, confirming the account exists.*

### 4. Inspect Marc's settings and query the domain account

I opened Marc's properties to check the **Display name** on the **General** tab and the sign-in names on the **Account** tab. I also reviewed the profile fields and logon hours.

- The [account actions menu](Screenshots/15-marc-account-actions-menu.png) shows where **Disable Account** and **Reset Password** are available. The capture shows the menu only.
- The [General tab](Screenshots/16-marc-display-name-properties.png) confirms that the **Display name** is `Marc`.
- The [Address tab](Screenshots/17-marc-address-properties.png) shows **Australia** in the country/region field. The [Telephones tab](Screenshots/18-marc-telephone-properties.png) and [Organization tab](Screenshots/19-marc-organization-properties.png) show empty fields. I reviewed these pages. Any saved edits remain unverified.
- The [Account tab](Screenshots/20-marc-logon-name-and-account-options.png) confirms `Marc@northstar.com` and `NORTHSTAR\Marc` as sign-in names and shows the **Unlock account** option unchecked.
- The [Logon Hours dialog](Screenshots/21-marc-logon-hours.png) shows **Logon Permitted** for all seven days and all hours.

I ran `net user marc /domain` from an Administrator Command Prompt to check the directory account.

![Command Prompt showing the successful domain account query for Marc](Screenshots/22-marc-domain-account-query.png)

*The query returned `Marc` as the user name and full name, with `Domain Users` membership and all logon hours allowed. **Account active** showed **Yes**, and **Last logon** showed **Never**.*

Password resets, account disabling or unlocking, and a successful sign-in remain unverified.

### 5. Create and confirm the Kevin account

I used the same **New User** wizard in the **Users** container for the second lab account. The [Kevin creation wizard](Screenshots/23-kevin-new-user-logon-names.png) shows `Kevin` in the first-name and full-name fields, with sign-in names `Kevin@northstar.com` and `NORTHSTAR\Kevin` entered in the logon fields.

![Active Directory Users and Computers listing Kevin and Marc as User objects](Screenshots/24-kevin-and-marc-user-objects.png)

*Both `Kevin` and `Marc` appear with type **User** in the domain's **Users** container.*

Kevin's separate **Display name** property, account status, and sign-in remain unverified.

## Evidence pending review

Three originals are retained without links. `08-host-and-guest-empty-share.png` shows host account labels. `09-host-file-visible-in-guest.png` also shows a personal certificate preview. `13-marc-initial-password-entry.png` shows masked password fields.
