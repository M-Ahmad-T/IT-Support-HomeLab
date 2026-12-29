# SR-001 — Onboard a Windows 11 workstation

## Request

Simulated home lab service request to prepare a Windows 11 workstation, join it to `northstar.com`, and verify that a standard domain user can sign in. I also tested administrative Remote Desktop access from the workstation to the lab domain controller.

## Work performed

I booted the VM from the Windows 11 ISO, selected Windows 11 Pro, renamed the workstation to `Desktop01`, and configured the two VMs on the VirtualBox host-only network. I set the workstation address to `10.1.10.3` and entered `10.1.10.2` as preferred DNS. I joined `northstar.com` from System Properties and checked the computer object, user session, and RDP connection. [Part 4 case study](../P4_Windows%2011%20Domain%20Join/README.md)

## Validation

| Check | Observed result | Evidence |
| --- | --- | --- |
| Installation and rename | Setup ran with Windows 11 Pro selected, the desktop loaded, and AD listed the renamed computer as `DESKTOP01`. | [Edition selection](../P4_Windows%2011%20Domain%20Join/Screenshots/02-windows-11-pro-edition-selection.png), [desktop](../P4_Windows%2011%20Domain%20Join/Screenshots/27-marc-signed-in-desktop.png), [computer object](../P4_Windows%2011%20Domain%20Join/Screenshots/25-desktop01-ad-computer-object.png) |
| Client IPv4 and DC reachability | `ipconfig` reported `10.1.10.3`. The domain name resolved to `10.1.10.2` and returned four replies. | [Client IP](../P4_Windows%2011%20Domain%20Join/Screenshots/19-client-ipconfig.png), [ping result](../P4_Windows%2011%20Domain%20Join/Screenshots/17-client-domain-ping-success.png) |
| Domain join accepted | Windows displayed the `northstar.com` welcome dialog and requested a restart. | [Join acceptance notes and reason the captures are held locally](../P4_Windows%2011%20Domain%20Join/README.md#3-join-the-domain-and-verify-the-user-sign-in) |
| Computer object present | ADUC listed a `DESKTOP01` Computer object under `northstar.com → Computers`. | [ADUC listing](../P4_Windows%2011%20Domain%20Join/Screenshots/25-desktop01-ad-computer-object.png) |
| Domain user sign-in | The sign-in screen targeted `NORTHSTAR`, and the workstation reached Marc's desktop. The credential screen is held locally. | [Sign-in evidence notes](../P4_Windows%2011%20Domain%20Join/README.md#3-join-the-domain-and-verify-the-user-sign-in), [Marc's desktop](../P4_Windows%2011%20Domain%20Join/Screenshots/27-marc-signed-in-desktop.png) |
| Administrative RDP | A session to `10.1.10.2` reached the server desktop. The client had reported an untrusted certificate issuer. | [Certificate warning](../P4_Windows%2011%20Domain%20Join/Screenshots/33-rdp-untrusted-certificate-warning.png), [connected session](../P4_Windows%2011%20Domain%20Join/Screenshots/34-rdp-connected-dc-session.png) |

## Final status

**Completed in the home lab.** The workstation join and Marc's sign-in were observed. The optional RDP session also succeeded. A trusted-certificate retest, separate secure-channel check, and alternate DNS verification remain pending.
