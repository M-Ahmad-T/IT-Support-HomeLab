# Part 2 — Active Directory Deployment

I turned my Windows Server VM into the first domain controller for the `northstar.com` home lab. I wanted a directory I could use to practice the account administration, domain sign-in, and DNS troubleshooting that come up in IT and system support.

## Lab environment

| Setting | Confirmed value |
| --- | --- |
| Platform | Oracle VirtualBox |
| Guest OS | Windows Server 2022 Standard Evaluation, build 20348 |
| Server name | `DC-01` |
| Forest root and DNS domain | `northstar.com` |
| Domain NetBIOS name | `NORTHSTAR` |
| Forest and domain functional levels | Windows Server 2016 |
| Controller capabilities | Writable domain controller, global catalog, DNS Server |

## Deployment

### 1. Rename the server

In **Server Manager → Local Server**, I opened the computer name settings and changed `WIN-NP4Q5L0FO77` to `DC-01`. I restarted the VM and checked that Local Server showed the new hostname while the server was still in `WORKGROUP`.

![Computer Name dialog showing DC-01 and a restart requirement](Screenshots/02-rename-pending-restart.png)

*Windows recorded the new hostname and prompted me to restart.*

### 2. Install Active Directory Domain Services

I used the **Add Roles and Features** wizard in Server Manager to install **Active Directory Domain Services (AD DS)** on `DC-01`. I included the management tools, which gave me the Active Directory PowerShell module and administrative consoles. Server Manager reported that the role installation succeeded and offered a separate promotion step.

Installing the role added the software and tools. Promotion initialized the `northstar.com` forest and configured `DC-01` to operate as its first domain controller.

### 3. Configure the forest and promote DC-01

I used the graphical AD DS Configuration Wizard to choose **Add a new forest** and entered `northstar.com` as the root domain. I kept the NetBIOS name `NORTHSTAR` and chose Windows Server 2016 for both functional levels. I enabled DNS Server on the domain controller and left DNS delegation off. This let the lab's DNS server host the domain's records, including the records clients use to find a domain controller. I also set a Directory Services Restore Mode (DSRM) password for recovery.

I used **View script** to review the generated PowerShell, then left the wizard and ran `Install-ADDSForest` in elevated Windows PowerShell. The console showed the DSRM prompts and then began validating the prerequisites. The deployment was configured to restart automatically.

![Elevated Windows PowerShell showing the Install-ADDSForest command](Screenshots/14-powershell-forest-install-command.png)

*The command entered in PowerShell shows the new forest name, DNS options, and directory paths.*

### 4. Verify the deployment after reboot

| What I checked | What I expected | What I observed |
| --- | --- | --- |
| Sign-in context using `whoami` | A domain account in the `NORTHSTAR` context | The command returned the domain Administrator account. |
| Server identity using `systeminfo` | `DC-01` operating as a domain controller for `northstar.com` | Windows reported `DC-01`, `Primary Domain Controller`, and domain `northstar.com`. The logon server was `\\DC-01`. |
| Forest identity using `Get-ADForest` | Root domain `northstar.com` and `DC-01.northstar.com` as a global catalog | The output showed both and reported `Windows2016Forest`. |
| Directory access using Active Directory Users and Computers | The `northstar.com` domain available in the console | The console listed `northstar.com` as a domain. |

![Get-ADForest output showing the root domain and global catalog](Screenshots/18-powershell-forest-verification.png)

*The live forest query identifies northstar.com and lists DC-01 as a global catalog.*

![System information showing the domain, logon server, and Ethernet configuration](Screenshots/20-systeminfo-domain-logon-and-network.png)

*The operating system reports northstar.com as the domain and DC-01 as the logon server. The Ethernet adapter still reports DHCP enabled.*

## Skills practiced

- Renaming a Windows server and checking the result after restart
- Installing a Windows Server role and promoting a domain controller with PowerShell
- Configuring forest, domain, and DNS settings for a new AD DS deployment
- Verifying sign-in context, server identity, and directory access with Windows tools

## Lab resources

- [Screenshot folder](Screenshots/)
- [KB-002 — Deploying Active Directory](../Knowledge-Base/KB-002-Deploying-Active-Directory.md)
