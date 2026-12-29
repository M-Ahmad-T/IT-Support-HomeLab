# KB-002 — Joining Windows 11 to an Active Directory domain

Use this procedure to onboard a Windows 11 workstation to an existing AD DS domain. This lab used `Desktop01` and `northstar.com`. [Part 4 case study](../P4_Windows%2011%20Domain%20Join/README.md)

## Before you start

- Use Windows 11 Pro, Enterprise, or another domain-join-capable edition. Have a local administrator account and an account with permission to join the device to the domain. [Microsoft Learn — Join a computer to a domain](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/join-computer-to-domain)
- Confirm that the workstation can reach the domain controller and a DNS server that resolves the AD domain. For this VirtualBox lab, attach the client and DC to the same host-only adapter and connect both virtual cables.
- Confirm the workstation name and check that the client and DC clocks agree. Keep VM console access for the restart.

## Procedure

1. In **Settings → System → About**, use **Rename this PC** if needed. Restart when prompted and verify the new name in **About**.
2. Open the Ethernet adapter's **Internet Protocol Version 4 (TCP/IPv4)** properties. Use the address and subnet assigned for your network. Point the preferred DNS server at an AD-capable resolver. This lab used `10.1.10.3` with mask `255.0.0.0` and preferred DNS `10.1.10.2`. Use an alternate resolver only if it can resolve the AD domain.
3. Run `ipconfig` to check the client address, then ping the domain name, for example `ping northstar.com`. In this lab the name resolved to `10.1.10.2`. A reply checks name resolution and reachability to that address. Domain-controller discovery and join permissions need separate checks.
4. Open **Settings → System → About → Domain or workgroup**. On the **Computer Name** tab, select **Change → Domain** and enter the domain's DNS name. Supply authorized join credentials, confirm the welcome message, and restart to apply the change.

## Verify the result

1. After restart, open the client's **Computer Name** tab and confirm it lists the expected domain.
2. On the DC, open **Active Directory Users and Computers**. Find the expected Computer object in **Computers** or the assigned organizational unit.
3. At the client sign-in screen, choose **Other user** and use a standard domain account, such as `NORTHSTAR\Marc` in the lab. Confirm the desktop loads and check that the session belongs to the intended domain account.

## Troubleshooting

- If the domain cannot be found, start with the virtual cable, subnet, client DNS settings, and connectivity to an AD DNS server. Verify DNS service records for domain-controller discovery even if a ping by name works.
- If the domain is reachable but the join is rejected, save the exact error, check join permissions and existing computer objects, and review `C:\Windows\Debug\Netsetup.log` before retrying. [Microsoft Learn — Domain join troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/active-directory-domain-join-troubleshooting-guidance)
