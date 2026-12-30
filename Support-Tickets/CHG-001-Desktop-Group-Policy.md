# CHG-001 — Windows desktop Group Policy changes

This retrospective home-lab record documents the desktop changes captured in Part 8. [Lab walkthrough](../P8_Group%20Policy%20and%20Windows%20Desktop%20Management/README.md)

| Field | Record |
| --- | --- |
| Change scope | **Default Domain Policy** at the `northstar.com` domain root, **User Configuration**. The intended test was on the Windows 11 lab client. User filtering and domain-wide application were not verified. |
| Change date | |
| Approval | |
| Rollback date | |
| Rollback result | |

## Work performed

- Set Desktop Wallpaper to **Enabled** with `\\DC-01\Wallpaper\Wallpaper.jpg` and **Center**. The sharing dialog displayed Marc at **Read**, and the folder Security tab showed read-related access. [Wallpaper policy](../P8_Group%20Policy%20and%20Windows%20Desktop%20Management/Screenshots/08-09-desktop-wallpaper-unc-policy.png)
- Enabled **Remove Change Password**, **Remove Task Manager**, and **Remove Logoff**. **Remove Lock Computer** stayed **Not configured**. [Editor readback](../P8_Group%20Policy%20and%20Windows%20Desktop%20Management/Screenshots/08-14-ctrl-alt-del-enabled-policies.png)
- Selected **Enabled** for the policy that removes access to **Shut Down**, **Restart**, **Sleep**, and **Hibernate**. [Power policy dialog](../P8_Group%20Policy%20and%20Windows%20Desktop%20Management/Screenshots/08-16-power-menu-policy-enabled.png)

## Validation and rollback

The Windows 11 desktop showed a changed wallpaper. Ctrl+Alt+Del showed **Lock**, **Switch user**, and **Cancel**. The Start quick-link power submenu showed **Sign out** only. Validation was limited to the captured session and menus. The effective policy for the signed-in account and any rollback remain unverified. [Client Ctrl+Alt+Del capture](../P8_Group%20Policy%20and%20Windows%20Desktop%20Management/Screenshots/08-17-client-ctrl-alt-del-menu.png) · [Verification report](../P8_Group%20Policy%20and%20Windows%20Desktop%20Management/Verification-Report.md)
