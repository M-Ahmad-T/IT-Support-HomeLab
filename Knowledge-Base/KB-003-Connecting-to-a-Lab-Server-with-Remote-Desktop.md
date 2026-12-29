# KB-003 — Connecting to a lab server with Remote Desktop

This procedure uses Windows Remote Desktop Connection from a domain workstation to a Windows Server VM. In Part 4, the client was `Desktop01` and the target was `DC-01` at `10.1.10.2`. [Part 4 case study](../P4_Windows%2011%20Domain%20Join/README.md)

## Before you start

- Confirm the target and its address on the trusted lab network. Have administrative access for configuring the target, an account authorized for remote logon, and a firewall rule that permits the required access on that network. [Microsoft Learn — Enable Remote Desktop](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/remotepc/remote-desktop-allow-access)

## Procedure

1. On the server, open **System Properties → Remote**, select **Allow remote connections to this computer**, keep **Network Level Authentication** required, and apply the settings.
2. Open **Select Users** and verify access for the authorized account. The lab dialog showed `NORTHSTAR\Administrator` already had access. [Server settings](../P4_Windows%2011%20Domain%20Join/Screenshots/29-dc-remote-desktop-and-nla.png)
3. On the workstation, open **Remote Desktop Connection** and enter the approved server address. The lab targeted `10.1.10.2`. Connect with the account authorized for remote logon. [Client connection dialog](../P4_Windows%2011%20Domain%20Join/Screenshots/31-rdp-target-dc-ip-address.png)
4. If the client reports an identity or certificate warning, check the hostname and certificate trust before proceeding. For routine access, use the hostname on a trusted server certificate. [Microsoft Learn — Remote Desktop certificates](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/remote-desktop-services-certificates)

## Verification

Confirm that the remote desktop loads and the connection bar shows the expected destination. From inside the remote session, verify the remote identity and Ethernet address. The lab session displayed Server Manager, `whoami /fqdn` returned the domain Administrator's distinguished name, and `ipconfig` showed `10.1.10.2`. [Connected session](../P4_Windows%2011%20Domain%20Join/Screenshots/34-rdp-connected-dc-session.png)

The lab client reported an untrusted certificate issuer for `DC-01.northstar.com`. The session succeeded after continuing in the lab. A trusted-certificate retest remains pending. [Certificate warning](../P4_Windows%2011%20Domain%20Join/Screenshots/33-rdp-untrusted-certificate-warning.png)
