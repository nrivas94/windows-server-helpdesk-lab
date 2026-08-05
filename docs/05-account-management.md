\# Active Directory Account Management



\## Overview



This section documents common Active Directory account-administration and troubleshooting tasks performed in the Windows Server 2022 help desk environment.



The tasks simulate requests and incidents that an entry-level IT support technician may encounter, including new-user creation, password resets, disabled accounts, expired accounts, logon restrictions, and account lockouts.



\## Objectives



\- Create and maintain Active Directory user accounts

\- Review and update user properties

\- Reset user passwords

\- Enable and disable accounts

\- Configure account expiration

\- Configure permitted logon hours

\- Reproduce common Windows sign-in errors

\- Identify and unlock a locked domain account



\## Lab Accounts



The domain accounts used for testing were stored in the 'Lab Users' location within Active Directory Users and Computers.



Fictional or lab-only information was used so that the environment did not expose real employee information.



!\[Lab user accounts]windows-server-helpdesk-lab\\screenshots\\05-account-management\\01-lab-users-accounts



\## User Properties



Active Directory user objects contain information that can help identify an employee and organize the account within the company.



Available fields include:



\- Display name

\- Description

\- Job title

\- Department

\- Company

\- Manager

\- Contact information



I reviewed and updated the properties of the test account 'Laura Valdez' and 'Bob'



!\[Active Directory user properties]windows-server-helpdesk-lab\\screenshots\\05-account-management\\02-user-account-properties.png



\## Disabling and Enabling Accounts



A domain account can be disabled when access must be temporarily suspended or when a user leaves the organization.



I disabled the test account and confirmed that Active Directory displayed the disabled-account icon.



!\[Disabled Active Directory account]windows-server-helpdesk-lab\\screenshots\\05-account-management\\03-disabled-user-bob-account.png



I then attempted to sign into the Windows 11 client with the disabled account. Windows prevented authentication and displayed an account-disabled message.



!\[Disabled account sign-in error]windows-server-helpdesk-lab\\screenshots\\05-account-management\\04-disabled-account-signin-error.png



After testing, I re-enabled the account and verified that normal authentication was restored.



\## Logon-Hour Restrictions



Active Directory can restrict the days and hours during which a user is permitted to authenticate.



I temporarily restricted the test account during the current time period.



!\[User logon-hour configuration]windows-server-helpdesk-lab\\screenshots\\05-account-management\\05-user-logon-hours.png



When the user attempted to sign in during the restricted period, Windows denied authentication and displayed a time-restriction message.



!\[Logon-hours sign-in error]windows-server-helpdesk-lab\\screenshots\\05-account-management\\06-logon-hours-signin-error.png



After verification, I restored the user’s permitted logon schedule.



\## Account Expiration



Account-expiration settings can be used for temporary employees, contractors, interns, or other accounts that should stop functioning after a defined date.



I temporarily configured the test account with an expired date and confirmed that Windows denied the sign-in attempt.



!\[Expired account sign-in error]windows-server-helpdesk-lab\\screenshots\\05-account-management\\07-account-expiration-setting.png



After testing, the expiration setting was returned to its original configuration.



\## Password Reset



Active Directory Users and Computers allows authorized support personnel to reset a domain user’s password.



During the reset process, the support technician may also require the user to change the temporary password at the next sign-in.



No passwords or temporary credentials are displayed in this repository.



\## Account Lockout Scenario



To simulate a common help desk incident, I entered an incorrect password repeatedly until the account reached the domain’s configured lockout threshold.



The user was then unable to authenticate to the Windows 11 client.



On the domain controller, I opened the user’s Active Directory properties and confirmed that the account was locked.



!\[Locked Active Directory account]windows-server-helpdesk-lab\\screenshots\\05-account-management\\09-locked-account.png



I cleared the lockout status and verified that the user could successfully authenticate again.



!\[Successful login after account unlock]windows-server-helpdesk-lab\\screenshots\\05-account-management\\10-acccount-unlocked-verification



