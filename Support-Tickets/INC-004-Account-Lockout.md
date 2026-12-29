# INC-004 — Active Directory account lockout

## Reported symptom

In this simulated helpdesk incident, Marc could no longer sign in to `Desktop01` with his `NORTHSTAR` account. Windows displayed an incorrect-password message, followed by a message that the account was locked out. [Incorrect password](../P5_Group%20Policy%20and%20Account%20Troubleshooting/Screenshots/34-workstation-incorrect-password-message.png) · [Lockout denial](../P5_Group%20Policy%20and%20Account%20Troubleshooting/Screenshots/35-workstation-account-lockout-denial.png)

## Investigation and diagnosis

I opened **Active Directory Users and Computers → Marc → Properties → Account**. The dialog reported that Marc was currently locked out on that domain controller. GPMC showed a threshold of **3 invalid logon attempts**, a **360-minute** lockout, and a **30-minute** counter reset in the Default Domain Policy. The client and ADUC messages confirmed an account lockout. The number of attempts and any matching DC Security event remain unverified. [ADUC lockout state](../P5_Group%20Policy%20and%20Account%20Troubleshooting/Screenshots/36-aduc-confirms-marc-locked-out.png) · [Configured policy](../P5_Group%20Policy%20and%20Account%20Troubleshooting/Screenshots/33-gpmc-lockout-policy-settings.png)

## Action taken

I selected **Unlock account** in Marc's Account properties and returned to the workstation to retry the sign-in. The screenshot captures the unlock selection with **Apply** available. A separate saved-state readback is unavailable. [Unlock selection](../P5_Group%20Policy%20and%20Account%20Troubleshooting/Screenshots/37-aduc-unlock-account-selected.png)

## Validation and status

**Resolved in the lab.** A captured retry on Marc's tile was followed by a loaded desktop on Desktop01. This validates workstation access for the recorded retest sequence. A post-login identity check, confirmation of live DC authentication, and Event ID 4740 remain unverified. The retry prompt is retained locally for privacy review. [Desktop after the retry](../P5_Group%20Policy%20and%20Account%20Troubleshooting/Screenshots/39-workstation-desktop-after-unlock-retest.png) · [Part 5 walkthrough](../P5_Group%20Policy%20and%20Account%20Troubleshooting/README.md)
