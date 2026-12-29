# Part 4 — Windows 11 Domain Join

## Objective

I onboarded a Windows 11 workstation in VirtualBox, joined it to my `northstar.com` home lab, and tested a domain user sign-in and Remote Desktop access to the domain controller.

## Lab environment

| Setting | Captured value |
| --- | --- |
| Windows 11 VM | VirtualBox titles show `Windows 11 Lab` in early captures and `Windows 11` in later ones. Setup shows **Windows 11 Pro (x64)** selected. A later desktop confirms setup reached a usable system, while the installed edition page is outside the capture. |
| Workstation hostname | `DESKTOP-1T07TI6` before renaming, `Desktop01` after the rename, and `DESKTOP01` in Active Directory |
| Domain controller | `DC-01.northstar.com`, Windows Server 2022. The VirtualBox window title is `Server 2022 (Before Win11 vm created)`. |
| Active Directory domain | DNS name `northstar.com` and sign-in domain `NORTHSTAR` |
| VirtualBox network for the join | Adapter 1 on both VMs showed **Host-only Adapter**, `VirtualBox Host-Only Ethernet Adapter`, and **Virtual Cable Connected**. An earlier client capture showed **Bridged Adapter** with its virtual cable disconnected. |
| IPv4 and subnet mask | DC `10.1.10.2` and client `10.1.10.3`, both with `255.0.0.0` (/8) |
| Default gateway | `10.1.10.1` appeared in both guests' `ipconfig` output. The device behind that address and its routing role remain unverified. |
| DNS configuration entered | Both IPv4 dialogs showed preferred `10.1.10.2` and alternate `10.1.10.1`. The client resolved `northstar.com` to `10.1.10.2`. Which resolver answered and whether the alternate DNS worked remain unverified. |

## Configuration and verification

### 1. Install Windows 11 and name the workstation

The VM initially reported **No bootable medium found**. I selected `Windows11.iso` as the boot media. The next screen shows Windows Setup running with **Windows 11 Pro** selected. The guest reached the desktop after the out-of-box setup. One early screen shows `Kevin` typed as a device name, but the first hostname I could verify in **Settings → System → About** was `DESKTOP-1T07TI6`. I then entered `Desktop01` in **Rename this PC**. The later About page and System Properties showed `Desktop01` before the join, and AD showed `DESKTOP01` afterward.

- The [boot error and ISO selection](Screenshots/01-vm-no-bootable-medium-and-iso.png) show the startup error and the installer image I selected. The [Windows Setup screen](Screenshots/02-windows-11-pro-edition-selection.png) shows the installer then loaded and identifies the edition selected.
- The [early device-name entry](Screenshots/03-oobe-device-name-entry.png) shows `Kevin` typed in the device name field. The [network setup screen](Screenshots/05-oobe-offline-network-screen.png) shows Ethernet as disconnected and offers **I don't have internet**.
- The [original About page](Screenshots/09-client-original-hostname-and-specifications.png) shows the generated hostname, 80 GB storage and 3.98 GB installed RAM. A later About capture shows 5.96 GB. The captures leave the exact VirtualBox allocation and reason for the difference unverified.
- The [rename dialog](Screenshots/10-desktop01-rename-request.png) shows `Desktop01` entered while the old name is still active. The later About page shows `Kevin` as a **Local Account**, separate from the `NORTHSTAR` lab accounts. A local **Set Password** dialog was captured with masked fields. The save result remains unverified.

### 2. Configure the host-only network and check connectivity

The client was shown on host-only networking early in setup, then on a bridged adapter with its virtual cable disconnected, and finally back on the same named host-only adapter as the server with the cable connected. The later settings and successful lab traffic support the host-only topology. The final client setting showed **Allow VMs** for promiscuous mode. The server showed **Deny**. Whether that setting was required remains unverified.

- The [initial client settings](Screenshots/04-client-initial-host-only-adapter.png) show host-only mode with the virtual cable connected. The [bridged client settings](Screenshots/07-client-bridged-adapter-cable-disconnected.png) show a later selection of the host's Intel Wi-Fi 6 AX203 interface with the virtual cable disconnected.
- The [server adapter](Screenshots/11-dc-host-only-adapter.png) and [later client adapter](Screenshots/14-client-host-only-adapter-cable-connected.png) show Adapter 1 attached to the same named host-only network with the virtual cables connected.
- The [server IPv4 dialog](Screenshots/12-dc-ipv4-and-dns-entry.png) and [client IPv4 dialog](Screenshots/16-client-ipv4-and-dns-entry.png) show the addresses, subnet mask, gateway, and DNS server entries before closing the dialogs. Part 2 captured the server using DHCP. These Part 4 captures show manual addressing and matching IPv4 output for this run.
- The [client Ethernet properties](Screenshots/15-client-ethernet-protocol-options.png) show IPv4 checked and IPv6 unchecked during setup. The capture leaves any effect on the join unverified.

![Client Command Prompt after pinging northstar.com](Screenshots/17-client-domain-ping-success.png)

*On the client, `ping northstar.com` resolved the name to `10.1.10.2` and returned four replies with zero packet loss. This checked name resolution and ICMP reachability.*

- The [server command output](Screenshots/18-dc-domain-identity-and-ipconfig.png) shows `whoami /fqdn` returning the domain Administrator's distinguished name and `ipconfig` reporting `10.1.10.2`. The [client `ipconfig` output](Screenshots/19-client-ipconfig.png) reports `10.1.10.3`. Both report the same mask and gateway.

### 3. Join the domain and verify the user sign-in

From **Settings → System → About → Domain or workgroup**, I opened **Computer Name → Change**, selected **Domain**, and entered `northstar.com`. System Properties still showed `WORKGROUP` during entry. I supplied the domain join credentials. Windows displayed **Welcome to the northstar.com domain**, then asked for a restart. The domain entry, welcome, and restart captures are held locally for review because the background shows device identifiers or the capture includes masked credentials.

![DESKTOP01 listed in the Computers container on DC-01.northstar.com](Screenshots/25-desktop01-ad-computer-object.png)

*Active Directory Users and Computers on `DC-01.northstar.com` listed `DESKTOP01` as a Computer under `northstar.com → Computers`. This confirms the directory object exists.*

At the next sign-in screen I selected **Other user**, entered `Marc` while Windows displayed **Sign in to: NORTHSTAR**, and reached the desktop. Part 3 recorded the logon name `NORTHSTAR\Marc` and the display name `Marc`. The sign-in capture is held locally because it shows a masked password.

![Windows 11 desktop with Marc shown in Start](Screenshots/27-marc-signed-in-desktop.png)

*The Start menu shows Marc in a loaded Windows session. Together with the domain sign-in screen, this supports a successful domain user sign-in. A separate client-side identity or secure-channel check remains pending.*

### 4. Verify Remote Desktop from the workstation to DC-01

On `DC-01`, I opened **System Properties → Remote** and selected **Allow remote connections to this computer** with Network Level Authentication required. **Select Users** reported that `NORTHSTAR\Administrator` already had access. On Windows 11, I opened **Remote Desktop Connection**, targeted `10.1.10.2`, and chose the domain Administrator account for the remote session.

- The [server Remote settings](Screenshots/29-dc-remote-desktop-and-nla.png) show the selected RDP and NLA settings and the account with existing access.
- The [client connection dialog](Screenshots/31-rdp-target-dc-ip-address.png) shows the DC's IP entered as the destination.
- The [certificate warning](Screenshots/33-rdp-untrusted-certificate-warning.png) names `DC-01.northstar.com` and reports that its issuing authority is untrusted. I continued in the lab and reached the server desktop. Certificate remediation and a warning-free retest remain unverified.

![Windows 11 VM displaying an RDP session to 10.1.10.2](Screenshots/34-rdp-connected-dc-session.png)

*The RDP connection bar shows `10.1.10.2`. Inside the remote desktop, Server Manager is visible, `whoami /fqdn` identifies the domain Administrator, and `ipconfig` shows the DC's address.*

## Lessons learned

- Check the VirtualBox network mode and virtual cable state before troubleshooting inside Windows. Then check the guest address and whether the domain name resolves.
- Collect evidence at each checkpoint. The Windows welcome dialog, AD computer object, and loaded user session answer different questions.
- Record certificate trust separately from connection success. The lab RDP session worked while the client reported an untrusted certificate.

## Verification still pending

- Capture the installed Windows edition and the client's post-restart Computer Name tab, then record the signed-in domain identity and machine secure-channel status from `Desktop01`.
- Check the workstation's effective DNS server list and AD DNS service-record resolution. Identify the role of `10.1.10.1` and verify whether it answers DNS or forwards traffic.
- Retest RDP by the DC's FQDN after configuring and validating a trusted certificate.

## Lab resources

- [Workstation onboarding service request](../Support-Tickets/SR-001-Workstation.md)
- [Windows 11 domain join runbook](../Knowledge-Base/KB-002-Joining-Windows-11-to-Domain.md)
- [Remote Desktop runbook](../Knowledge-Base/KB-003-Connecting-to-a-Lab-Server-with-Remote-Desktop.md)
- [Lab network diagram](../Network-Diagrams/Lab-Plan.md)

Video credit is pending the title or URL of the reference used for this lab.

Nine original captures are preserved locally in `Screenshots/Review/` and excluded from Git. They contain masked credential fields, device or product identifiers, or both.
