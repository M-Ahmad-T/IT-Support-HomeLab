# Part 7 — Shared Folders, Permissions and Security Groups

## Objective

I set up a parent SMB share and a separate departmental share in my home lab. I tested each path from Windows 11, moved Tech access from an individual user entry to an Active Directory security group, and checked that a file created from the client appeared on the server.

## Lab environment

| Component | Lab details |
| --- | --- |
| File server and domain controller | Windows Server 2022 on `DC-01`, running in Oracle VirtualBox |
| Client | Windows 11 in VirtualBox. I documented the workstation name `Desktop01` in [Part 4](../P4_Windows%2011%20Domain%20Join/README.md). |
| Domain and lab user | `northstar.com` (`NORTHSTAR`). AD displays the lab user as Marc, with the sign-in name `Marc@northstar.com`. |
| Server network settings shown | IPv4 `10.1.10.2`, subnet mask `255.0.0.0`, gateway `10.1.10.1`, preferred DNS `10.1.10.2`, and alternate DNS `10.1.10.1`. [IPv4 properties](Screenshots/02-dc01-ipv4-and-dns-settings.png) |
| Parent share | `C:\Shares\Northstar` published as `\\DC-01\Northstar` |
| Departmental share | `C:\Shares\Northstar\Tech` published separately as `\\DC-01\Tech` and mapped on the client as `Z:` |
| Access group | `NORTHSTAR\Tech`, a Global Security group in the domain's Users container |

## 1. Check connectivity and create the Northstar share

From the Windows 11 client, I ran `ping northstar.com`. The name resolved to `10.1.10.2` and all four replies came back. I then opened **Server Manager → File and Storage Services → Shares → New Share**, chose **SMB Share - Quick**, and selected the `C:\` volume on `DC-01`. The wizard showed `C:\Shares\Northstar` and `\\DC-01\Northstar` for the name I entered. [Client ping](Screenshots/03-client-ping-northstar.png) · [Share name and paths](Screenshots/09-northstar-share-name-and-paths.png)

The wizard initially showed **Full Control** for **Everyone** at the SMB share level. In **Customize permissions**, I disabled NTFS inheritance on the Northstar folder and converted inherited entries into explicit entries. I removed the two `Users` entries. The resulting list showed Full Control for SYSTEM and Administrators on the folder, subfolders and files, and Full Control for CREATOR OWNER on subfolders and files only. The SMB wizard then reported that share creation and setting SMB permissions completed. [Initial permissions](Screenshots/11-northstar-initial-permissions.png) · [NTFS list after removing Users](Screenshots/14-northstar-users-entries-removed.png)

![New Share Wizard reports that the share was successfully created](Screenshots/16-northstar-share-created.png)

*Server Manager reported that it created the SMB share and set its SMB permissions.*

## 2. Publish Tech and grant Marc direct access

I created `Tech` under `C:\Shares\Northstar`. Its Sharing tab initially showed the nested path `\\DC-01\Northstar\Tech`. In **Advanced Sharing**, I enabled **Share this folder** with the share name `Tech` and removed the default **Read** entry for **Everyone**. The next permissions screen showed an empty share permissions list at that stage. [Nested path](Screenshots/20-tech-path-through-northstar.png) · [Everyone Read entry](Screenshots/21-tech-share-everyone-read.png) · [Cleared share permissions](Screenshots/22-tech-share-permissions-cleared.png)

On the **Security** tab, I added Marc directly to the Tech folder. The NTFS editor showed **Allow Modify** checked and **Full control** clear. I then used **Sharing → Share**. The Network Access dialog showed Marc at **Contribute** while I was selecting **Read/Write**. Windows confirmed that the folder was shared at `\\DC-01\Tech`, and the later sharing dialog showed Marc as **Read/Write** before I removed his entry. [Marc's NTFS permissions](Screenshots/24-tech-ntfs-marc-modify.png) · [Direct share confirmation](Screenshots/26-tech-direct-share-confirmed.png) · [Marc's Read/Write entry](Screenshots/41-tech-remove-marc-menu.png)

## 3. Test both shares and map Tech as Z:

On the client, I browsed `\\DC-01` in File Explorer. Windows denied access to `\\DC-01\Northstar`. I opened the separate `\\DC-01\Tech` share and Explorer displayed its empty folder. [Initial Tech access](Screenshots/29-client-tech-share-open.png)

![Windows reports a permissions error for the Northstar share](Screenshots/28-client-northstar-access-denied.png)

*File Explorer listed the Northstar share, but opening `\\DC-01\Northstar` returned a permissions error.*

In **This PC → Map network drive**, I entered `\\DC-01\Tech` for `Z:` and left **Reconnect at sign-in** checked. Explorer showed the mapped drive under **Network locations**. In the `C:\Users\marc` client profile, `net use` reported `OK` for the `Z:` mapping. It also listed a connection to `\\DC-01\Northstar` with no drive letter. The Northstar entry records a connection, while the earlier Explorer error records the result of trying to open the folder. [Map network drive settings](Screenshots/32-tech-z-drive-mapping-settings.png) · [Mapped drive in Explorer](Screenshots/33-tech-z-drive-in-explorer.png)

![The net use output shows drive Z mapped to the Tech share](Screenshots/34-tech-z-drive-net-use.png)

*`net use` confirmed `Z:` was mapped to `\\DC-01\Tech` at this point in the exercise.*

## 4. Replace direct access with the Tech security group

In **Active Directory Users and Computers → northstar.com → Users**, I created the **Tech** Global Security group and selected Marc in its **Members → Add** dialog. The capture shows the name resolved in the picker and the group listed in ADUC. The saved Members list was not captured. [Global Security group settings](Screenshots/37-aduc-tech-global-security-group.png) · [Marc resolved in the member picker](Screenshots/38-aduc-tech-marc-member-selection.png)

I removed Marc's **Read/Write** entry from the Tech sharing dialog and tried opening the mapped drive again. The mapping was still visible, and Windows reported that it could not access `\\DC-01\Tech\`. [Marc's direct entry before removal](Screenshots/41-tech-remove-marc-menu.png)

![Windows reports access denied for the mapped Tech share](Screenshots/42-client-tech-mapped-drive-access-denied.png)

*The `Z:` drive was still listed when Windows denied access to `\\DC-01\Tech\`.*

I added **Tech** in the sharing dialog. The screenshot shows **Read** selected and **Read/Write** marked in the menu. A saved SMB permissions value for the group is not captured. The next **Security** tab showed `NORTHSTAR\Tech` in the NTFS list with Marc's direct entry gone. The client then opened `\\DC-01\Tech` again. In the later Advanced Security Settings capture, the group had explicit **Allow Full control** on the Tech folder, subfolders and files. That is the last NTFS setting shown for the group. [Group sharing dialog](Screenshots/43-tech-group-sharing-options.png) · [Restored client access](Screenshots/45-client-tech-access-restored.png)

![Advanced Security Settings shows an explicit Full control entry for the Tech group](Screenshots/46-tech-ntfs-group-full-control.png)

*The NTFS list shows Full control for `NORTHSTAR\Tech` on the folder, subfolders and files.*

## 5. Verify a client write

After reopening the direct Tech UNC path, I used **New → Text Document** on the Windows 11 client. The final capture shows **New Text Document** in the client's Tech share and in `C:\Shares\Northstar\Tech` on the server. [Client file creation menu](Screenshots/48-client-tech-new-text-document-menu.png)

![New Text Document appears on both the Windows 11 client and the server](Screenshots/49-tech-test-file-client-and-server.png)

*The side-by-side capture verifies that a file created through `\\DC-01\Tech` appeared in the server's local Tech folder.*

## Lessons learned

- Two UNC paths can point into the same folder tree and give different access results. I tested the parent and the separately published Tech share individually.
- A mapped drive can remain visible after access is removed. Opening the share and creating a file gave me better checks than the drive icon alone.
- I recorded SMB sharing settings and NTFS folder permissions separately. The final file test verified a create operation. The group’s saved SMB permission level was not captured.

## Verification still pending

- The saved Tech group membership, the identity and group membership used by the client in the final retest, and a separate access test with a non-member account were not captured.
- Reconnecting `Z:` after sign-in or reboot, and editing or deleting files after the group change, were not verified. The final file test used the direct UNC path.
- `HR` and `Hedgefund` appeared as [local folders](Screenshots/35-northstar-department-folders.png). Share configuration and client access for those folders were not captured.
