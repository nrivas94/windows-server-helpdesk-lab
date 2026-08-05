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



\## SUP-1: Domain Account Locked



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



!\[Jira Ticket Resolved]windows-server-helpdesk-lab\\screenshots\\08-helpdesk-scenarios\\15-jira-sup1-ticket-resolved.png



\# Skills Demonstrated



\-Active Directory account-lockout troubleshooting

\-Password-policy testing

\-Account unlocking

\-Temporary-password workflow

\-Domain authentication verification

\-Jira incident documentation



\## SUP-2: Disabled Domain Account



\# User-Reported Issue



The user reported receiving a message that the account had been disabled and could not be used to sign into the Windows 11 domain workstation.



\# Incident Simulation



On CA-DC-01, I opened Active Directory Users and Computers, right-clicked Laura’s account, and selected Disable Account.



I then attempted to sign into the Windows 11 VM using Laura’s credentials.



Windows displayed a message stating that the account had been disabled.



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\08-helpdesk-scenarios\\05-sup2-account-disabled-scenario.png"



\# Investigation



I returned to Active Directory Users and Computers and confirmed that Laura’s user object displayed the disabled-account status.



The issue affected only Laura’s account, while the Windows 11 client remained connected to the domain.



\# Root Cause



Laura’s Active Directory account had been administratively disabled.



A disabled domain account cannot authenticate even when the correct password is entered.



\# Resolution



I right-clicked Laura’s account in Active Directory Users and Computers and selected Enable Account.



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\08-helpdesk-scenarios\\06-sup2-enable-account.png"



\# Verification



I attempted the Windows 11 sign-in again using valid credentials.



Laura successfully authenticated to the domain workstation.



I then ran:



whoami

echo %logonserver%



The output confirmed Laura’s domain identity and the authenticating domain controller.



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\08-helpdesk-scenarios\\07-sup2-successful-domain-login.png"



Jira Resolution



The investigation and corrective action were documented in Jira Service Management.



The incident was marked Resolved after successful authentication was verified from the Windows 11 workstation.



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\08-helpdesk-scenarios\\16-jira-sup2-ticket-resolved.png"



\# Skills Demonstrated

\-Active Directory account-status investigation

\-Disabling and enabling domain users

\-Windows authentication troubleshooting

\-Command-line identity verification

\-Jira resolution documentation


\## SUP-3: Access Denied to Personal Shared Folder



\# User-Reported Issue



The user reported receiving an Access Denied message when attempting to open the Personal shared folder.



The user could sign into the domain workstation and communicate with the server, but could not access the protected network resource.



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\08-helpdesk-scenarios\\08-sup3-shared-drive-access-denied-scenario.png"



\# Incident Simulation



On CA-DC-01, I located the Personal shared folder and opened:



Properties

\-Sharing

\-Advanced Sharing

\-Permissions



I removed Laura from the folder’s share-level permissions.



I then attempted to access the folder from the Windows 11 workstation while signed in as Laura.



Windows displayed an Access Denied message.



\# Investigation



I confirmed the following:



1. Laura could authenticate to the domain.

2\. The Windows 11 client could communicate with CA-DC-01.

3\. The UNC path was correct.

4\. The Personal share remained available.

5\. Laura was missing from the share-level permission list.



Because the network path and server connectivity were working, the problem was isolated to the shared-folder permissions.



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\08-helpdesk-scenarios\\09-sup3-user-not-permitted.png"



\# Root Cause



Laura had been removed from the Personal folder’s share-level permissions.



The user therefore lacked permission to access the shared resource over the network.



Resolution



I returned to:



Properties

→ Sharing

→ Advanced Sharing

→ Permissions



I added Laura back to the permission list and granted:



\-Change

\-Read



The user was not granted Full Control.



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\08-helpdesk-scenarios\\10-sup3-user-added-to-permissions.png"



Verification



Laura attempted to access the Personal shared folder again from the Windows 11 domain workstation.



The folder opened successfully.



The user was also able to create or modify a test file, confirming that the assigned Change permission was functioning.



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\08-helpdesk-scenarios\\11-sup3-successful-access-to-personal-drive.png"



Jira Resolution



The missing share-level permissions were documented as the root cause.



The corrective actions and successful access test were entered into Jira, and the ticket was moved to Resolved.



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\08-helpdesk-scenarios\\17-jira-sup3-ticket-resolved.png"



\# Skills Demonstrated

\-UNC path testing

\-Shared-folder troubleshooting

\-Share-level permission administration

\-Read and Change permission assignment

\-Least-privilege access control

\-Client-side access verification

\-Jira incident resolution



\## SUP-4: Personal Network Drive Missing



\# User-Reported Issue



The user reported that the personal P: network drive was missing after signing into the Windows 11 domain workstation.



The user could authenticate successfully, but the expected personal drive did not appear in File Explorer.



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\08-helpdesk-scenarios\\12-sup4-mapped-drive-missing-scenario.png"



\# Incident Simulation



On CA-DC-01, I opened Laura’s Active Directory properties and selected the Profile tab.



Under Home folder, I removed the configured P: drive assignment and UNC path.



Laura then signed out and signed back in.



The P: drive no longer appeared in File Explorer.



\# Investigation



I reviewed the following items:



1. Laura could authenticate to the domain.

2\. The Windows 11 client could communicate with the file server.

3\. The Personal folder still existed.

4\. Laura retained permission to access the folder.

5\. The P: drive was absent from File Explorer.

6\. Laura’s Active Directory Profile tab no longer contained a home-drive mapping.



Because direct folder access remained available but the drive letter was missing, the issue was identified as a mapping configuration problem rather than a file-permission problem.



Root Cause



Laura’s Active Directory home-folder configuration was missing.



Without a configured drive letter and UNC path, Windows did not automatically map the personal folder during domain sign-in.



Resolution



I opened Laura’s Active Directory properties and restored the home-folder configuration.





Drive letter: P:

Home-folder path: \\\\CA-DC-01\\Nrivastech\\Personal



Laura then signed out and signed back in so that the updated profile settings could be applied.



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\08-helpdesk-scenarios\\13-sup4-mapped-drive-configured.png"



Verification



The P: drive reappeared in File Explorer and opened successfully.



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\08-helpdesk-scenarios\\14-sup4-access-to-drive-confirmation.png"



Jira Resolution



The missing Active Directory home-folder configuration was documented as the root cause.



The corrected drive assignment, UNC path, and successful verification were entered into Jira Service Management.



The incident was then moved to Resolved.



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\08-helpdesk-scenarios\\18-jira-sup4-ticket-resolved.png"



\# Skills Demonstrated

\-Active Directory Profile administration

\-Home-folder mapping

\-Mapped-drive troubleshooting

\-UNC path verification

\-Sign-out and sign-in testing

\-Jira incident resolution


