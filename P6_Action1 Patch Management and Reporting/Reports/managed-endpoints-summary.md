# Managed Endpoints — Sanitised Inventory Summary

I exported **Managed Endpoints** from **Built-in Reports → IT Asset Management → Managed Endpoints** on 30 December 2026. This summary was transcribed from the downloaded Action1 HTML file. It retains the lab hostname and omits the Action1 agent identifier.

| Endpoint | Operating system | Reported status | Last seen | Endpoint group | Response |
| --- | --- | --- | --- | --- | --- |
| `DC-01.northstar.com` | Windows Server 2022 | Connected | 30 Dec 2026, 12:57:06 AM | New Endpoints | Cached on 30 Dec 2026 at 1:05:44 AM |

The export shows one item, no filter, and **Live and Cached** as the report response setting. It was generated at **1:06:30 AM**. Times are as displayed in the report with no time zone shown. The row was cached, so this is an inventory snapshot. [Redacted HTML export](../Screenshots/25-managed-endpoints-html-export.png)

## Related inventory views

| Action1 view | What I checked |
| --- | --- |
| [Hardware Summary](../Screenshots/27-hardware-summary-report.png) | Action1 reported an x64-based VirtualBox system, a 50 GB generic disk, and an Intel PRO/1000 MT Desktop Adapter. It showed `0 Gb` for RAM and `Unknown` for RAM type, so the actual memory allocation remains unverified. |
| [Installed Software](../Screenshots/28-installed-software-report.png) | The three visible entries were Action1 Agent, Microsoft Edge, and Oracle VirtualBox Guest Additions. |

[Part 6 lab walkthrough](../README.md)
