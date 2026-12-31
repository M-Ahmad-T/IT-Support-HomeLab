# IT Support Home Lab

I built this simulated IT support home lab for Northstar Technologies. I deployed a Windows domain in VirtualBox, then used it to practise workstation support, account recovery and service desk operations.

## Technologies and Skills

| Area | Technologies and skills |
| --- | --- |
| Windows and virtualisation | Windows Server 2022, Windows 11, Oracle VirtualBox |
| Identity and policy | Active Directory, account recovery, security groups, Group Policy |
| Networking and access | IPv4, DNS, SMB file shares, Remote Desktop (RDP) |
| Endpoint management | Action1 agent enrolment, patch deployment and inventory reporting |
| Service desk | Jira Service Management, JQL queues, service-level agreements (SLAs) |
| Diagnostics and documentation | PowerShell, Event Viewer, support tickets, knowledge base articles and verification reports |

## Featured Work

- **Flagship project** · [Part 9 — Jira Service Management and Active Directory Support](P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/README.md). I configured a customer portal, JQL queues and priority-based SLA targets, then handled four simulated cases through closure.
- **Incident case study** · [NISD-2 — Active Directory account lockout](Support-Tickets/NISD-2-Active-Directory-Account-Lockout.md). I used Event 4740 to identify the caller workstation, checked the unlock in PowerShell and verified the restored domain session with `whoami`.
- **Troubleshooting article** · [KB-013 — Missing Jira resolution options](Knowledge-Base/KB-013-Troubleshooting-Jira-Resolution-Options.md). I diagnosed an empty Resolution list, configured the options and verified that NISD-1 could be resolved and closed.

## Network Architecture

![Northstar home lab network topology with Active Directory and Jira Service Management](Network-Diagrams/AD%20administration%20with%20JIRA.png)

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

I enrolled `DC-01` in Action1, found five missing updates, submitted a one-time deployment, and exported the Managed Endpoints report. I observed 16% progress in the captured deployment run.

### [Part 7 — Shared Folders, Permissions and Security Groups](P7_Shared%20Folders%2C%20Permissions%20and%20Security%20Groups/README.md)

I created the Northstar and Tech SMB shares on `DC-01` and mapped Tech as `Z:` on the Windows 11 client. I moved Tech access from a direct user entry to an Active Directory security group, retested access, and verified that a file created from the client appeared in the server folder.

### [Part 8 — Group Policy and Windows Desktop Management](P8_Group%20Policy%20and%20Windows%20Desktop%20Management/README.md)

I configured a shared wallpaper and desktop menu restrictions in the lab's Default Domain Policy. On Windows 11, I observed the new wallpaper and checked which options remained in the Ctrl+Alt+Del screen and the Start quick-link power menu. [Verification report](P8_Group%20Policy%20and%20Windows%20Desktop%20Management/Verification-Report.md)

### [Part 9 — Jira Service Management and Active Directory Support](P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/README.md)

I tested the customer and agent views, then used PowerShell, Windows Security events and client checks to investigate domain account issues. [Configuration](P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Service-Desk-Configuration.md) · [Verification](P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Verification-Report.md) · [Performance report](P9_Jira%20Service%20Management%20and%20Active%20Directory%20Support/Performance-Report.md)

[NISD-1 — Service desk validation](Support-Tickets/NISD-1-Service-Desk-Validation.md) · [NISD-3 — Password reset](Support-Tickets/NISD-3-Domain-Password-Reset.md) · [NISD-4 — Disabled account](Support-Tickets/NISD-4-Disabled-Employee-Account.md)

## Knowledge base

- [Deploying Active Directory](Knowledge-Base/KB-001-Deploying-Active-Directory.md) covers installing the role, promoting the first domain controller, and verifying the deployment.
- [Joining Windows 11 to an Active Directory domain](Knowledge-Base/KB-002-Joining-Windows-11-to-Domain.md) covers client setup, domain membership, and sign-in verification.
- [Connecting to a lab server with Remote Desktop](Knowledge-Base/KB-003-Connecting-to-a-Lab-Server-with-Remote-Desktop.md) covers server settings, account access, and connection validation.
- [Diagnosing a missing Group Policy wallpaper](Knowledge-Base/KB-012-Troubleshooting-Group-Policy-Wallpaper.md) covers policy scope, the image path and permissions, and verification after sign-in.
- [Configuring Jira queues with JQL](Knowledge-Base/KB-016-Configuring-Jira-Queues-with-JQL.md) covers filters and queue checks for agents.
- [Unlocking AD accounts](Knowledge-Base/KB-007-Unlocking-AD-Accounts.md), [authorised password resets](Knowledge-Base/KB-014-Authorised-AD-Password-Reset.md) and [restoring disabled AD accounts](Knowledge-Base/KB-015-Restoring-Disabled-AD-Accounts.md) explain how to diagnose and verify domain account recovery.
