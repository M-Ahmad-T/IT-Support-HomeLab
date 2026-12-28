# Part 1 — Installing Windows Server 2022 in VirtualBox

## Objective

I installed Windows Server 2022 in Oracle VirtualBox to give my IT support home lab a Windows Server VM I could sign in to and administer through the graphical desktop.

## Tools and VM settings

I used Oracle VirtualBox to create and configure the VM, Windows Server 2022 installation media to install the guest, and Server Manager and Windows Settings to verify the result.

| Setting | My configuration |
| --- | --- |
| VM name | `Server 2022` |
| Guest OS profile | Windows Server 2022 (64-bit) |
| Base memory | 8,192 MB (8 GB) |
| Virtual CPUs | 2, with a 100% processing cap |
| Boot firmware | BIOS (UEFI disabled) |
| Installation method | Manual, with VirtualBox unattended installation unchecked |
| Installed edition | Windows Server 2022 Standard Evaluation with Desktop Experience |

## Deployment and verification

### 1. Create and configure the VM

I created a VM named `Server 2022`, chose the Windows Server 2022 (64-bit) guest profile, and left unattended installation unchecked. In VirtualBox's System settings, I allocated 8,192 MB of RAM and 2 virtual CPUs.

![VirtualBox Motherboard settings showing 8,192 MB of base memory](Screenshots/02-vm-memory-settings.png)

*The Motherboard tab shows the 8,192 MB memory allocation and UEFI disabled.*

![VirtualBox Processor settings showing two CPUs and a 100 percent processing cap](Screenshots/03-vm-processor-settings.png)

*The Processor tab shows 2 virtual CPUs and a 100% processing cap.*

### 2. Install Windows Server 2022

I ran Windows Setup in the VM and installed Windows Server 2022 Standard Evaluation with Desktop Experience on the VM's virtual disk. The Desktop Experience gave me the graphical desktop and Server Manager for the administration tasks I wanted to practice.

### 3. Sign in to the Windows desktop

After installation, I signed in and confirmed that the Windows desktop loaded inside VirtualBox. The desktop watermark identified the running edition as Windows Server 2022 Standard Evaluation.

![Windows Server 2022 desktop running in Oracle VirtualBox](Screenshots/04-server-desktop.png)

*The Windows desktop loaded in the VM after installation.*

### 4. Check Server Manager and Windows Settings

I verified that the Server Manager dashboard loaded and listed one server. In **Settings → System → About**, I confirmed that Windows reported **Windows Server 2022 Standard Evaluation**, a **64-bit operating system**, and **8.00 GB of installed RAM**. The memory reported by Windows matched the allocation I set in VirtualBox.

![Server Manager dashboard showing one server and Local Server status indicators](Screenshots/05-server-manager.png)

*Server Manager loaded and showed one server. The Local Server tile flagged two events and six services.*

## Lessons learned

I learned to verify a VM's memory from inside the guest as well as in VirtualBox, and to review the Local Server status indicators before moving on to server configuration.
