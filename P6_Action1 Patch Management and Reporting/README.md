# Part 6 — Action1 Patch Management and Reporting

## Objective

I used Action1 to onboard my Windows Server home lab endpoint, review its missing updates, submit a one-time deployment, and export an endpoint inventory report. The agent checked in and the deployment began downloading updates. I observed **16%** progress in Automation History.

## Lab environment

| Item | What I used |
| --- | --- |
| Managed endpoint | `DC-01.northstar.com`, the lab domain controller |
| Guest OS | Windows Server 2022 Standard Evaluation |
| Virtualization | Oracle VirtualBox |
| Installer transfer | VirtualBox shared folder `helpdesk_lab`, mapped as `Z:` in the guest |
| Management tools | Action1 web console, Windows Installer, and Task Manager |

## Configuration and verification

### 1. Transfer the MSI and check guest connectivity

I opened **Endpoints → Install Agent** in Action1 and obtained the Windows MSI. I put it in the host's shared folder and confirmed it was visible on the server's `Z:` drive.

Before running the MSI, I switched the server's IPv4 and DNS settings from manual entry to automatic and temporarily set VirtualBox Adapter 1 to **Bridged Adapter** on the host's Wi-Fi interface. A browser in the guest then loaded the Google home page.

![VirtualBox Adapter 1 set to temporary bridged networking](Screenshots/08-temporary-bridged-adapter.png)

*The adapter screen shows Bridged Adapter selected with the virtual cable connected. The MAC address is redacted.*

### 2. Install the agent and verify check-in

I ran the MSI from `Z:`. Windows displayed an Open File security warning. The Action1 Setup Wizard then reached its completion screen. I confirmed enrollment separately in **Endpoints**, where Action1 listed `DC-01.northstar.com` as **Connected** in **New Endpoints**.

![Action1 Agent Setup Wizard at its completion screen](Screenshots/11-agent-setup-completed.png)

*The server reached the end of the Action1 installer.*

![Action1 Endpoints lists DC-01 as Connected](Screenshots/12-endpoint-first-check-in.png)

*Action1 shows that the endpoint checked in. This early view still showed **Collecting...** for the user field and **Up-to-date** for missing updates. The later Missing Updates view provided the baseline I used for deployment.*

### 3. Review and submit the update deployment

I opened the endpoint's **Missing Updates** tab and found five entries. Two were marked **Critical**, and three had **Unspecified** severity in the detail view. I selected all five and opened **Deploy Updates**.

![Action1 Missing Updates shows five updates selected for DC-01](Screenshots/14-five-updates-selected.png)

*The selection includes both critical updates and all three remaining entries.*

| KB | Update listed by Action1 | Severity shown |
| --- | --- | --- |
| `KB5010475` | .NET Framework cumulative update preview | Unspecified |
| `KB5122882` | Cumulative update for Microsoft server operating system version 21H2 | Critical |
| `KB5139776` | .NET Framework cumulative update for Microsoft server operating system version 21H2 | Critical |
| `KB2267602` | Microsoft Defender Antivirus security intelligence update | Unspecified |
| `KB890830` | Windows Malicious Software Removal Tool x64 | Unspecified |

I scoped the job to [one connected endpoint](Screenshots/16-deployment-target-endpoint.png). The [deployment options](Screenshots/15-deployment-reboot-settings.png) show **Automatically reboot, if required**, a message to logged-on users with a **1-hour** timeout, and **Deactivate updates in Windows settings** selected. The [schedule](Screenshots/17-deployment-run-once-schedule.png) shows **Run once → Run now** with a **24-hour** completion deadline. I submitted the job. The captured settings show my selections before submission.

### 4. Check Automation History

[Automation Details](Screenshots/18-automation-waiting-for-endpoint.png) first showed **Running** while waiting for the endpoint. A later detail view showed **Running** and [downloading `KB5010475`](Screenshots/20-automation-downloading-update.png).

![Action1 Automation History shows 16 percent and no finish time](Screenshots/21-automation-history-16-percent.png)

*The latest history capture shows 16% for DC-01. Action1 recorded a start time of 10:31 AM on 30 December 2026 and displayed **Never** under **Finished**. The download and progress records establish that the job started.*

### 5. Review and export inventory

I opened **Built-in Reports → IT Asset Management → Managed Endpoints**. I used **Tools → Export to HTML** and opened the generated report. It contained one endpoint row marked **Connected**, with a response marked **Cached**. I also opened the Microsoft Print to PDF preview.

![Redacted Managed Endpoints HTML export showing one row](Screenshots/25-managed-endpoints-html-export.png)

*The export records one Windows Server 2022 endpoint in New Endpoints, with its last-seen time and cached response status. The agent identifier is redacted.*

I reviewed **Hardware Summary** and **Installed Software**. Hardware Summary identified the VirtualBox system and showed RAM as **0 Gb / Unknown**. Installed Software listed **Action1 Agent**, **Microsoft Edge**, and **Oracle VirtualBox Guest Additions**. The [sanitised inventory summary](Reports/managed-endpoints-summary.md) records the exported row and the inventory findings.

## Additional evidence

| Capture | What it shows |
| --- | --- |
| [Agent download page](Screenshots/01-agent-download-page.png) | The Windows MSI option was available. |
| [Shared-folder transfer](Screenshots/05-agent-msi-in-shared-folder.png) | The host and server views show the MSI on the shared drive. |
| [Static IPv4 and DNS](Screenshots/06-server-static-ipv4-and-dns.png) and [automatic IPv4 and DNS](Screenshots/07-server-automatic-ipv4-and-dns.png) | The first dialog shows the existing manual settings. The next shows automatic addressing and DNS selected. |
| [Guest browser check](Screenshots/09-guest-browser-connectivity.png) | The guest could load an external web page after the networking changes. |
| [Open File warning](Screenshots/10-agent-msi-run-warning.png) | Windows presented a confirmation before starting the MSI from the shared drive. |
| [Missing Updates before selection](Screenshots/13-endpoint-missing-updates.png) | Action1 listed five missing updates before the job was configured. |
| [Endpoint Agent processes](Screenshots/19-endpoint-agent-processes.png) | Task Manager showed the agent running. |
| [Built-in report categories](Screenshots/22-built-in-report-categories.png), [Managed Endpoints view](Screenshots/23-managed-endpoints-report.png), and [export options](Screenshots/24-managed-endpoints-export-options.png) | These show the reporting path, the single endpoint row, and the available export formats. |
| [PDF print preview](Screenshots/26-managed-endpoints-pdf-preview.png) | Microsoft Print to PDF was selected in the print dialog. |
| [Hardware Summary](Screenshots/27-hardware-summary-report.png) and [Installed Software](Screenshots/28-installed-software-report.png) | These show the inventory views I reviewed for the managed endpoint. |

## Lessons learned

- Check installer completion, agent check-in, and update discovery separately. The first connected view and the later missing-update list showed different states.
- Read the Automation History status separately from the deployment options. The options show how I submitted the job, and the history shows its observed progress.
- Check the report response type before using an export to describe an endpoint's current state.

## Evidence handling

Sensitive originals are retained in the Git-ignored `Screenshots/Review/` folder. The portfolio screenshots were cropped or had identifying pixels replaced. Review captures **02**, **03**, and **04** remain private only because they expose an organisation-specific installer link, a sign-in screen, or unrelated personal material. The original HTML export was kept outside the repository.
