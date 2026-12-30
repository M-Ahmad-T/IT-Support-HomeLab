# Part 8 — Desktop policy verification

I reconstructed this report from the lab screenshots. The Group Policy editor establishes the values shown there. The Windows 11 captures establish what was visible in that specific session.

| Setting or check | Expected behavior | Observed result and evidence |
| --- | --- | --- |
| Desktop Wallpaper · **Enabled**, `\\DC-01\Wallpaper\Wallpaper.jpg`, **Center** | An in-scope user with read access to the specified image sees it as the desktop background. | **Observed visually.** A new background was visible on Windows 11. The exact source file, style as rendered, and a fresh sign-in were not verified. The client image is retained locally for privacy. [Editor settings](Screenshots/08-09-desktop-wallpaper-unc-policy.png) |
| Wallpaper SMB and NTFS read access | The affected user can open the exact image over the UNC path. | **Inconclusive.** Explorer listed the share. The share dialog showed Marc at **Read**, and the folder security tab showed **Read & execute**, **List folder contents**, and **Read**. No open-file test or final JPG listing was captured. [Client share list](Screenshots/08-04-client-wallpaper-share-listed.png) · [SMB dialog](Screenshots/08-08-wallpaper-smb-read.png) · [NTFS permissions](Screenshots/08-07-wallpaper-folder-ntfs-read.png) |
| Enable screen saver / Prevent changing desktop background · **Not configured** in the Personalization capture | These two settings impose no separate restriction in this GPO at that stage. | **Viewed only.** No screen saver or wallpaper-change test was captured. [Personalization baseline](Screenshots/08-02-personalization-policy-baseline.png) |
| Remove Change Password · **Enabled** | The on-demand password change option is hidden on Ctrl+Alt+Del. | **Observed.** The option was absent from the Windows Security screen. No mandatory password-change prompt was tested. [Editor](Screenshots/08-14-ctrl-alt-del-enabled-policies.png) · [Client](Screenshots/08-17-client-ctrl-alt-del-menu.png) |
| Remove Task Manager · **Enabled** | Task Manager is unavailable from Ctrl+Alt+Del. | **Observed on Ctrl+Alt+Del.** The quick-link shortcut was still listed in the private client capture. Launching it was not tested. [Editor](Screenshots/08-14-ctrl-alt-del-enabled-policies.png) · [Ctrl+Alt+Del screen](Screenshots/08-17-client-ctrl-alt-del-menu.png) |
| Remove Logoff · **Enabled** | The sign-out command is hidden on the Ctrl+Alt+Del screen. | **Observed on Ctrl+Alt+Del.** The separate quick-link submenu still offered **Sign out** in the private client capture. [Editor](Screenshots/08-14-ctrl-alt-del-enabled-policies.png) · [Ctrl+Alt+Del screen](Screenshots/08-17-client-ctrl-alt-del-menu.png) |
| Remove Lock Computer · **Not configured** | This setting leaves **Lock** available unless another setting removes it. | **Observed.** **Lock** and **Switch user** remained visible. [Editor](Screenshots/08-14-ctrl-alt-del-enabled-policies.png) · [Client](Screenshots/08-17-client-ctrl-alt-del-menu.png) |
| Remove and prevent access to the Shut Down, Restart, Sleep, and Hibernate commands · **Enabled** selected | Affected Windows menus hide the power commands. | **Observed on the Start quick-link submenu.** It showed only **Sign out**. The original is private. A separate check of the standard Start Power menu or the Windows Security power button was not captured. [Editor](Screenshots/08-16-power-menu-policy-enabled.png) |

## Verification still pending

- Confirm the final filename and format on the share and open the exact UNC path as the affected user.
- Capture the client identity, a fresh sign-in, and applied Group Policy results. A control account comparison and the GPO filtering details were not captured.
- Check the standard Start Power menu and Windows Security power button separately. A rollback and post-rollback retest were not captured.
