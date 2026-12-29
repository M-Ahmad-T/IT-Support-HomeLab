# Home lab network

Updated from the original lab plan using the Part 4 captures of Adapter 1 and the two guests' IP configuration. [Part 4 case study](../P4_Windows%2011%20Domain%20Join/README.md)

```mermaid
flowchart TD
    host["Physical computer<br/>Host adapter address unverified"] --- vb["Oracle VirtualBox"]
    vb --- net["VirtualBox Host-Only Ethernet Adapter<br/>Adapter 1 on both VMs"]
    net --- dc["DC-01 · 10.1.10.2/8<br/>Windows Server 2022 · AD DS and lab DNS<br/>northstar.com"]
    net --- client["Desktop01 · 10.1.10.3/8<br/>Windows 11 domain member"]
    client -.->|Preferred DNS and verified RDP destination| dc
    net -.->|Configured gateway and alternate DNS| unknown["10.1.10.1<br/>Device and service roles unverified"]
```

Both guests reported mask `255.0.0.0` and gateway `10.1.10.1`. The dashed line to `10.1.10.1` represents a configured address whose role is unverified. [Server IP output](../P4_Windows%2011%20Domain%20Join/Screenshots/18-dc-domain-identity-and-ipconfig.png) · [Client IP output](../P4_Windows%2011%20Domain%20Join/Screenshots/19-client-ipconfig.png)

The join used the host-only settings shown in the later captures. The earlier bridged client setting had the virtual cable disconnected. [Server adapter](../P4_Windows%2011%20Domain%20Join/Screenshots/11-dc-host-only-adapter.png) · [Client adapter](../P4_Windows%2011%20Domain%20Join/Screenshots/14-client-host-only-adapter-cable-connected.png)
