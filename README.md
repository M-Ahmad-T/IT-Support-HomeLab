# IT-Support-HomeLab

I built this IT support home lab in Oracle VirtualBox to practice deploying Windows Server and administering an Active Directory domain. Each walkthrough documents the setup and shows what I verified.

## Lab walkthroughs

### [Part 1 — Windows Server Deployment](P1_Server%20Deployment/README.md)

I configured a VirtualBox VM with 8 GB of RAM and two virtual CPUs, installed Windows Server 2022 with Desktop Experience, and verified the installation in Server Manager and Windows Settings.

### [Part 2 — Active Directory Deployment](P2_Active%20Directory%20Deployment/README.md)

I renamed the server to `DC-01`, installed Active Directory Domain Services, and used PowerShell to promote it as the first domain controller for `northstar.com`. After restarting, I checked the domain context, forest configuration, and directory access.

### [Part 3 — Active Directory User Management](P3_Active%20Directory%20User%20Management/README.md)

I installed VirtualBox Guest Additions, verified that a host file appeared in the Windows Server guest, and created two domain users. I verified both accounts in Active Directory Users and Computers and checked Marc's account status and group membership with `net user marc /domain`.

## Knowledge base

- [Deploying Active Directory](Knowledge-Base/KB-001-Deploying-Active-Directory.md) covers installing the role, promoting the first domain controller, and verifying the deployment.
