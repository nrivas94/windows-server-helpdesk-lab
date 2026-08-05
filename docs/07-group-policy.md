\# Group Policy Configuration



\## Overview



This section documents the Group Policy settings configured and tested in the Windows Server 2022 Active Directory environment.



Group Policy was used to centrally manage domain password requirements, account-lockout behavior, desktop wallpaper settings, and selected Windows user-interface controls.



Because the original lab was completed before the portfolio documentation was created, the screenshots show the current configuration and reproduced policy tests.



\## Objectives



\- Review the Group Policy Management structure

\- Configure domain password settings

\- Configure account-lockout behavior

\- Deploy a desktop wallpaper through a shared UNC path

\- Confirm that users can read the wallpaper file

\- Restrict users from changing selected desktop settings

\- Test Windows user-interface restrictions

\- Verify applied policies from the Windows 11 client



\## Group Policy Environment



Group Policy Management was used to administer policies for the `nrivastech.com` Active Directory domain.



The environment contains the Default Domain Policy and any additional Group Policy Objects created for the lab.



!\[Group Policy Management structure]windows-server-helpdesk-lab\\screenshots\\07-group-policy\\01-group-policy-management.png



\## Password Policy



The domain password policy was configured through:



Computer Configuration

→ Policies

→ Windows Settings

→ Security Settings

→ Account Policies

→ Password Policy



Maximum Password Age: 90 days
Minimum Password Age: 1 days
Minimum Password Length: 10 characters

!\[Password Policy Verification]windows-server-helpdesk-lab\\screenshots\\07-group-policy\\02-password-policy.png



\## Account Lockout Policy



The account-lockout policy was configured to limit repeated unsuccessful authentication attempts.



Account Lockout Threshold: 3 invalid attempts

Account Lockout Duration: 360 minutes

Reset Lockout Counter After: 30 minutes



This policy was tested by entering an incorrect password repeatedly until a test account became locked. The account-management section documents the resulting help desk response and account-unlock procedure.



!\[Account Lockout Policy Confirmation]\\windows-server-helpdesk-lab\\screenshots\\07-group-policy\\03-account-lockout-policy.png



\## Desktop Wallpaper Deployment



A desktop wallpaper was deployed to the Windows 11 domain client through Group Policy.



The image was stored on a shared folder on CA-DC-01.



\\\\CA-DC-01\\Nrivastech\\Wallpaper\\home.png.png



!\[Wallpaper Settings]windows-server-helpdesk-lab\\screenshots\\07-group-policy\\04-wallpaper-policy-setting.png



\## Wallpaper File Permissions



The affected domain user required read access to both the shared folder and the image file.



The wallpaper folder permissions allowed the user to read and execute the file without granting unnecessary modification rights.



!\[Wallpaper File Permissions]windows-server-helpdesk-lab\\screenshots\\07-group-policy\\05-wallpaper-file-permissions.png



\## Client-Side Result



After the policy was applied and the user signed into Windows 11, the configured wallpaper appeared on the desktop.



The user was also prevented from changing the wallpaper through Windows personalization settings.



!\[Results]windows-server-helpdesk-lab\\screenshots\\07-group-policy\\06-wallpaper-applied.png



\## User-Interface Restriction Testing



Group Policy Administrative Templates were used to test selected Windows restrictions.



The tested policies included:



Remove and prevent access to the Shut Down, Restart, Sleep, and Hibernate Commands



These restrictions were configured for lab testing and verified while signed into the Windows 11 client as a domain user.



!\[User-Interface Restriction]windows-server-helpdesk-lab\\screenshots\\07-group-policy\\07-user-interface-restriction-policy.png

