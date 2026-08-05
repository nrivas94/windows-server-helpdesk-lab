\# Help Desk Troubleshooting Scenarios



\## Overview



This section documents four simulated help desk incidents completed within the NRivasTech Windows Server homelab.



The incidents were intentionally reproduced in a controlled environment using a Windows Server 2022 domain controller, a Windows 11 domain workstation, Active Directory Domain Services, shared folders, and Jira Service Management.



Each incident was entered into Jira Service Management and moved through a basic support workflow:



Open → Investigate / Work in Progress → Resolved



For every ticket, I documented:

\-The user-reported issue

\-The affected user and device

\-The confirmed root cause

\-The corrective action

\-Successful client-side verification



The affected account, Laura, was used as a domain test account for these scenarios



\## Lab Environment



Domain: nrivastech.com

Domain Controller: CA-DC-01

Server OS: Windows Server 2022

Client OS: Windows 11 Pro

Test User: Laura

Ticketing Platform: Jira Service Management

Shared Resource: \\\\CA-DC-01\\nrivastech\\Personal

Personal Drive Letter: P:



\## Jira Service Management



A Jira Service Management space named NrivasTech Help Desk was created to document the simulated incidents



Four tickets were created:
-SUP-1: User unable to sign in after repeated password attempts

\-SUP-2: User receives account disabled message when signing in
-SUP-3: User receives Access Denied when opening the Personal shared folder
-SUP-4: Personal network drive missing after domain sign-in



\## SUP-1



To reproduce the reported problem, I entered an incorrect password three times on the Windows 11 sign-in screen. The third unsuccessful attempt triggered the domain account-lockout policy.

!\[SUP-1 Scenario]windows-server-helpdesk-lab\\screenshots\\08-helpdesk-scenarios\\01-sup1-scenario.png



\# Root Cause



The root cause was the user account reached the domain’s configured invalid-password threshold after three incorrect sign-in attempts.



Active Directory automatically locked the account to prevent additional authentication attempts.



\#Resolution



The resolution was that I performed the following corrective actions:



\-Unlocked Laura’s Active Directory account.

\-Enabled User must change password at next logon.

\-Had the user sign into the Windows 11 workstation.

\-Allowed the user to create a new password during the next sign-in.

!\[Resolution Steps]windows-server-helpdesk-lab\\screenshots\\08-helpdesk-scenarios\\02-sup1-unlock-account.png

!\[Resolution Steps]windows-server-helpdesk-lab\\screenshots\\08-helpdesk-scenarios\\03-sup1-reset-password.png



\# Verification



The user successfully changed the password and signed into the Windows 11 domain workstation.



I then ran:



whoami

echo %logonserver%



The results confirmed the signed-in domain identity and showed that authentication was handled by the NRivasTech domain controller.

!\[Verification]windows-server-helpdesk-lab\\screenshots\\08-helpdesk-scenarios\\04-sup1-successful-domain-login.png



Jira Resolution



The investigation, root cause, corrective actions, and verification results were added to the Jira incident as an internal note.



The ticket was then moved to Resolved.



Skills Demonstrated

Active Directory account-lockout troubleshooting

Password-policy testing

Account unlocking

Temporary-password workflow

Domain authentication verification

Jira incident documentation



