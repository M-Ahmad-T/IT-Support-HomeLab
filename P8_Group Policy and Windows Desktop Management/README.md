# Part 8 — Group Policy and Windows Desktop Management

## Objective

I used Group Policy in my Northstar home lab to set a shared desktop wallpaper and change which desktop commands a user could see. I checked the Windows 11 desktop, Ctrl+Alt+Del screen, and Start quick-link menu after making the changes.

## Lab environment

| Component | Lab details |
| --- | --- |
| Domain controller | Windows Server 2022 on `DC-01.NORTHSTAR.COM` in Oracle VirtualBox |
| Client | Windows 11 in VirtualBox. Earlier lab evidence identifies the workstation as `Desktop01`. [Part 4](../P4_Windows%2011%20Domain%20Join/README.md) |
| Domain and GPO | `northstar.com`, **Default Domain Policy** linked at the domain root. The settings in this exercise are under **User Configuration**. |
| Wallpaper share | `C:\Shares\Wallpaper` on DC-01, shared as `\\DC-01\Wallpaper` |
| Lab account in the permissions screens | Marc, sign-in name `Marc@northstar.com`. The final client captures do not show the signed-in identity. |

## 1. Open the domain policy and check the starting state

I opened **Default Domain Policy** in Group Policy Management. The link is under `northstar.com`, so these user settings could reach eligible accounts across the domain. The captures do not show a separate pilot OU, dedicated GPO, control user test, or security or WMI filter settings. In the editor, I reviewed **Control Panel → Personalization** and opened **Desktop → Desktop**. **Enable screen saver**, **Prevent changing desktop background**, and **Desktop Wallpaper** all showed **Not configured** at this stage. [Personalization settings](Screenshots/08-02-personalization-policy-baseline.png) · [Wallpaper starting state](Screenshots/08-03-desktop-wallpaper-not-configured.png) · [Microsoft Learn on GPO scope](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-scope)

![Group Policy Management shows Default Domain Policy under northstar.com](Screenshots/08-01-default-domain-policy.png)

*The GPMC tree shows Default Domain Policy linked at the domain root. The editor shows the GPO open on DC-01.*

## 2. Prepare the Wallpaper share and check read permissions

On the Windows 11 client, Explorer listed **Wallpaper** under `\\DC-01`. On the server, I opened `C:\Shares\Wallpaper` and checked the sharing and folder permissions. In **Sharing → Share**, the **Network access** dialog showed Marc with **Read** and listed `\\DC-01\Wallpaper` as the share path. On the folder's **Security** tab, Marc had **Read & execute**, **List folder contents**, and **Read** checked under **Allow**. The client share listing was captured before the server permissions screens. The share creation itself and a client opening the exact image file were not captured. [Client share listing](Screenshots/08-04-client-wallpaper-share-listed.png) · [Marc's NTFS permissions](Screenshots/08-07-wallpaper-folder-ntfs-read.png)

![Wallpaper folder sharing dialog shows Read access for Marc](Screenshots/08-08-wallpaper-smb-read.png)

*The Sharing tab shows the UNC path. The adjacent Network access dialog shows Marc at Read.*

## 3. Set the desktop wallpaper and check the client

Under **User Configuration → Policies → Administrative Templates → Desktop → Desktop**, I set **Desktop Wallpaper** to **Enabled** and entered `\\DC-01\Wallpaper\Wallpaper.jpg` with style **Center**. Earlier server captures show a partly obscured local path in the editor, and Explorer identifies the file then visible in `C:\Shares\Wallpaper` as **PNG File**. The final policy field names a `.jpg`. The screenshots do not show a conversion, rename, or final server listing that reconciles those two captures. [Earlier server file listing](Screenshots/08-06-wallpaper-folder-png-listing.png)

![Desktop Wallpaper policy with Enabled, a UNC file path, and Center selected](Screenshots/08-09-desktop-wallpaper-unc-policy.png)

*The editor shows the UNC path and Center style entered for Desktop Wallpaper.*

In the next Windows 11 capture, I observed a new image as the desktop background. The original client capture is retained locally because the image contains personal information. The capture confirms the visual change in that session. The exact served file and the sign-in or policy refresh that preceded it remain unverified.

## 4. Configure and verify the Ctrl+Alt+Del options

I opened **User Configuration → Policies → Administrative Templates → System → Ctrl+Alt+Del Options**. All four options initially showed **Not configured**. The later editor list confirmed **Remove Change Password**, **Remove Task Manager**, and **Remove Logoff** were **Enabled**, while **Remove Lock Computer** still showed **Not configured**. [Initial options](Screenshots/08-11-ctrl-alt-del-policy-baseline.png) · [Configured options](Screenshots/08-14-ctrl-alt-del-enabled-policies.png)

On Windows 11, the Ctrl+Alt+Del screen showed **Lock**, **Switch user**, and **Cancel**. **Change a password**, **Task Manager**, and **Sign out** were absent from that screen. I did not capture a Task Manager launch test or a password change attempt.

![Windows 11 Ctrl+Alt+Del screen shows Lock, Switch user, and Cancel](Screenshots/08-17-client-ctrl-alt-del-menu.png)

*The Windows Security screen shows which commands remained available on that screen.*

## 5. Configure and check the power menu

Under **User Configuration → Policies → Administrative Templates → Start Menu and Taskbar**, I selected **Enabled** for **Remove and prevent access to the Shut Down, Restart, Sleep, and Hibernate commands**. In the final Windows 11 capture, the Start quick-link menu's **Shut down or sign out** submenu showed only **Sign out**. This is a separate menu from Ctrl+Alt+Del. The capture also showed a **Task Manager** shortcut in the quick-link menu. There is no launch result. I did not capture the standard Start Power menu or the Windows Security power button area separately. The quick-link capture is retained locally for privacy.

![Power command restriction policy with Enabled selected](Screenshots/08-16-power-menu-policy-enabled.png)

*The editor shows Enabled selected for the power command restriction.*

## Final state and lessons learned

- The last captures show the new desktop background, the reduced Ctrl+Alt+Del menu, and the quick-link power submenu with **Sign out** still present. No rollback is visible.
- The scope of a domain-linked policy and the read permissions on its wallpaper share are separate. The permissions shown for Marc do not establish file access for everyone in the GPO's scope.
- Record the exact wallpaper filename from the share and open it as the affected user before testing a fresh sign-in. In this lab, the file listing and policy path show different formats, so the visual change alone cannot settle which file Windows used.

## Supporting documentation

- [Verification report](Verification-Report.md) records configured settings, observed client behavior, and pending checks.
- [Retrospective change record](../Support-Tickets/CHG-001-Desktop-Group-Policy.md) records the change scope, validation, and rollback status.
- [Troubleshooting a missing Group Policy wallpaper](../Knowledge-Base/KB-012-Troubleshooting-Group-Policy-Wallpaper.md) gives a reusable support procedure.
