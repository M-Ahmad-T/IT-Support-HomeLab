# KB-001 — Deploying Active Directory

Use this procedure to deploy the first Active Directory Domain Services (AD DS) domain controller in a Windows Server home lab. The example creates the `northstar.com` forest on `DC-01`. The documented lab used Server Manager for role installation and configuration review, then Windows PowerShell for promotion. [Part 2 lab walkthrough](../P2_Active%20Directory%20Deployment/README.md)

## Before you start

- Start with a Windows Server 2022 VM. Sign in as its local Administrator and make sure you can reach the VM console after a restart.
- Confirm that you are creating a new forest on an isolated lab network. Choose the hostname, DNS domain name, and NetBIOS name before installing the role.
- Connect the server to the lab network. The captured lab adapter used DHCP.
- Prepare a strong Directory Services Restore Mode (DSRM) password and a secure place to store it. DSRM is a recovery mode for the domain controller.

## 1. Rename and restart the server

1. In **Server Manager → Local Server**, click the computer name.
2. In **System Properties → Computer Name**, click **Change** and enter `DC-01`. Leave the server in its workgroup.
3. Restart. Reopen **Local Server** and confirm that the computer name is `DC-01` before proceeding.

## 2. Install the AD DS role

1. Open **Server Manager → Manage → Add Roles and Features**.
2. Select **Role-based or feature-based installation** and choose `DC-01` from the server pool.
3. Select **Active Directory Domain Services**. Include the management tools and choose **Add Features**.
4. Continue to **Install** and wait for the success message. The post-deployment notification offers **Promote this server to a domain controller**.

## 3. Review the new forest settings

1. Open the promotion wizard from the Server Manager notification. Select **Add a new forest** and set the root domain name to `northstar.com`.
2. In **Domain Controller Options**, select Windows Server 2016 for both functional levels. Enable **DNS Server**. The first controller is writable and serves as a global catalog. Prepare to enter and confirm the DSRM password.
3. Leave DNS delegation off for this lab. A delegation is relevant when a parent DNS zone needs to direct queries to servers authoritative for a child zone.
4. In **Additional Options**, confirm the NetBIOS name `NORTHSTAR`. In **Paths**, review the defaults. The lab used `C:\Windows\NTDS` for the database and logs and `C:\Windows\SYSVOL` for SYSVOL.
5. On **Review Options**, select **View script**. Verify the domain name, functional levels, DNS choices, and paths. Close the wizard before using the PowerShell procedure below. [Microsoft Learn — Install Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-/)

## 4. Promote the server with PowerShell

On `DC-01`, open **Windows PowerShell** as Administrator. Run the following equivalent of the lab's wizard-generated command. The command leaves the confirmation prompt enabled for review.

```powershell
Import-Module ADDSDeployment

$forestSettings = @{
    DomainName           = 'northstar.com'
    DomainNetbiosName    = 'NORTHSTAR'
    ForestMode           = 'WinThreshold'
    DomainMode           = 'WinThreshold'
    InstallDns           = $true
    CreateDnsDelegation  = $false
    DatabasePath         = 'C:\Windows\NTDS'
    LogPath              = 'C:\Windows\NTDS'
    SysvolPath           = 'C:\Windows\SYSVOL'
    NoRebootOnCompletion = $false
}

Install-ADDSForest @forestSettings
```

Enter and confirm the DSRM password at the secure prompts and approve the deployment after reviewing the confirmation. Review the prerequisite output and wait for Windows to restart automatically after promotion. [Microsoft Learn — Install-ADDSForest](https://learn.microsoft.com/en-us/powershell/module/addsdeployment/install-addsforest?view=windowsserver2022-ps)

## 5. Confirm after reboot

1. Sign in with the domain Administrator account. In Command Prompt, run `whoami` and `systeminfo`. Check the domain account context, server name `DC-01`, and domain `northstar.com`.
2. In Windows PowerShell, run `Get-ADForest`. Confirm that the root domain is `northstar.com` and the global catalog list contains `DC-01.northstar.com`.
3. Open **Server Manager → Tools → Active Directory Users and Computers**. Confirm that the console displays `northstar.com`.
