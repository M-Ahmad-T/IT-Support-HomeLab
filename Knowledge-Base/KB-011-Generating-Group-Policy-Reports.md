# KB-011 — Generating Group Policy Reports

Use the GPO **Settings** tab for saved configuration and **Group Policy Results** or `gpresult` for policy as applied to a specific user and computer.

## What I captured in Part 5

Running `gpresult` without switches returned usage help. I also captured the GPMC Settings views for the saved password and lockout policies. The screenshots contain no `gpresult /r` result or HTML report. [Command help](../P5_Group%20Policy%20and%20Account%20Troubleshooting/Screenshots/29-gpresult-command-help.png) · [GPMC password settings](../P5_Group%20Policy%20and%20Account%20Troubleshooting/Screenshots/32-gpmc-password-policy-settings.png) · [GPMC lockout settings](../P5_Group%20Policy%20and%20Account%20Troubleshooting/Screenshots/33-gpmc-lockout-policy-settings.png)

## Reference procedure

1. In GPMC, select the intended GPO and open **Settings** for the configured values. To inspect applied policy remotely, run **Group Policy Results Wizard** for the affected computer and user, using an account authorized to read the results. [Microsoft Learn — Group Policy results](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-modeling-results)
2. For a local report, run these commands in Command Prompt on the affected computer. Use the affected user's session for user-scope data and the necessary administrative access for computer-scope data.

```cmd
gpresult /r
gpresult /h "%TEMP%\group-policy-results.html"
```

3. Review the report for the target computer, user, applied GPOs, and any filtering or processing errors. Open the HTML file locally and review it for device, user, and domain information before sharing. [Microsoft Learn — gpresult](https://learn.microsoft.com/windows-server/administration/windows-commands/gpresult)
