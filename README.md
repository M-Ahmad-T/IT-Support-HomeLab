# IT-Support-HomeLab

I built this IT support home lab in Oracle VirtualBox to practice deploying Windows Server and administering an Active Directory domain. Each walkthrough documents the setup and shows what I verified.

## Lab walkthroughs

### [Part 1 — Windows Server Deployment](P1_Server%20Deployment/README.md)

I configured a VirtualBox VM with 8 GB of RAM and two virtual CPUs, installed Windows Server 2022 with Desktop Experience, and verified the installation in Server Manager and Windows Settings.

### [Part 2 — Active Directory Deployment](P2_Active%20Directory%20Deployment/README.md)

I renamed the server to `DC-01`, installed Active Directory Domain Services, and used PowerShell to promote it as the first domain controller for `northstar.com`. After restarting, I checked the domain context, forest configuration, and directory access.

### [Part 3 — Active Directory User Management](P3_Active%20Directory%20User%20Management/README.md)

I installed VirtualBox Guest Additions, verified that a host file appeared in the Windows Server guest, and created two domain users. I verified both accounts in Active Directory Users and Computers and checked Marc's account status and group membership with `net user marc /domain`.

### [Part 4 — Windows 11 Domain Join](P4_Windows%2011%20Domain%20Join/README.md)

I joined the `Desktop01` Windows 11 workstation to `northstar.com` over the VirtualBox host-only network. I verified its computer object in Active Directory, signed in as the domain user Marc, and opened a Remote Desktop session to `DC-01`.

### [Part 5 — Group Policy and Account Troubleshooting](P5_Group%20Policy%20and%20Account%20Troubleshooting/README.md)

I reproduced four Windows sign-in failures in my home lab, checked Marc's account in Active Directory, and recorded the domain password and lockout settings. After selecting Unlock account in ADUC, I retried Marc's sign-in and reached the desktop. [Account lockout case study](Support-Tickets/INC-004-Account-Lockout.md)

### [Part 6 — Action1 Patch Management and Reporting](P6_Action1%20Patch%20Management%20and%20Reporting/README.md)

I enrolled `DC-01` in Action1, found five missing updates, submitted a one-time deployment, and exported the Managed Endpoints report. The last deployment capture showed 16% progress. Patch installation and reboot verification are pending.

### [Part 7 — Shared Folders, Permissions and Security Groups](P7_Shared%20Folders%2C%20Permissions%20and%20Security%20Groups/README.md)

I created the Northstar and Tech SMB shares on `DC-01` and mapped Tech as `Z:` on the Windows 11 client. I moved Tech access from a direct user entry to an Active Directory security group, retested access, and verified that a file created from the client appeared in the server folder.

### [Part 8 — Group Policy and Windows Desktop Management](P8_Group%20Policy%20and%20Windows%20Desktop%20Management/README.md)

I configured a shared wallpaper and desktop menu restrictions in the lab's Default Domain Policy. On Windows 11, I observed the new wallpaper and checked which options remained in the Ctrl+Alt+Del screen and the Start quick-link power menu. [Verification report](P8_Group%20Policy%20and%20Windows%20Desktop%20Management/Verification-Report.md)

## Knowledge base

- [Deploying Active Directory](Knowledge-Base/KB-001-Deploying-Active-Directory.md) covers installing the role, promoting the first domain controller, and verifying the deployment.
- [Joining Windows 11 to an Active Directory domain](Knowledge-Base/KB-002-Joining-Windows-11-to-Domain.md) covers client setup, domain membership, and sign-in verification.
- [Connecting to a lab server with Remote Desktop](Knowledge-Base/KB-003-Connecting-to-a-Lab-Server-with-Remote-Desktop.md) covers server settings, account access, and connection validation.
- [Diagnosing a missing Group Policy wallpaper](Knowledge-Base/KB-012-Troubleshooting-Group-Policy-Wallpaper.md) covers policy scope, the image path and permissions, and verification after sign-in.
