# Group Policy Configuration

## Overview

This section documents the Group Policy settings configured and tested in the Windows Server 2022 Active Directory environment.

Group Policy was used to centrally manage domain password requirements, account-lockout behavior, desktop wallpaper settings, and selected Windows user-interface controls.

Because the original lab was completed before the portfolio documentation was created, the screenshots show the current configuration and reproduced policy tests.

## Objectives

- Review the Group Policy Management structure
- Configure domain password settings
- Configure account-lockout behavior
- Deploy a desktop wallpaper through a shared UNC path
- Confirm that users can read the wallpaper file
- Prevent users from changing the desktop background
- Test a Windows user-interface restriction
- Verify applied policies from the Windows 11 client

## Group Policy Environment

Group Policy Management was used to administer policies for the `nrivastech.com` Active Directory domain.

The environment includes the Default Domain Policy and the policy settings used to manage the Windows 11 domain client.

![Group Policy Management structure](../screenshots/07-group-policy/01-group-policy-management.png)

## Password Policy

The domain password policy was configured through:

```text
Computer Configuration
→ Policies
→ Windows Settings
→ Security Settings
→ Account Policies
→ Password Policy
```

The configured password-policy values were:

| Setting | Configured value |
|---|---|
| Maximum password age | 90 days |
| Minimum password age | 1 day |
| Minimum password length | 10 characters |
| Enforce password history | Not defined |
| Password complexity requirements | Not defined |
| Store passwords using reversible encryption | Not defined |

![Domain password policy](../screenshots/07-group-policy/02-password-policy.png)

These settings establish centralized password requirements for domain user accounts.

## Account-Lockout Policy

The account-lockout policy was configured through:

```text
Computer Configuration
→ Policies
→ Windows Settings
→ Security Settings
→ Account Policies
→ Account Lockout Policy
```

The configured account-lockout values were:

| Setting | Configured value |
|---|---|
| Account lockout threshold | 3 invalid logon attempts |
| Account lockout duration | 360 minutes |
| Reset account lockout counter after | 30 minutes |
| Allow Administrator account lockout | Not defined |

![Account-lockout policy](../screenshots/07-group-policy/03-account-lockout-policy.png)

This policy was tested by entering an incorrect password three times until a test account became locked.

The account-management and help desk scenario sections document how the locked account was identified, unlocked, and successfully tested afterward.

## Desktop Wallpaper Deployment

A desktop wallpaper was deployed to the Windows 11 domain client through Group Policy.

The Desktop Wallpaper policy was configured through:

```text
User Configuration
→ Policies
→ Administrative Templates
→ Desktop
→ Desktop
→ Desktop Wallpaper
```

The policy was enabled and configured to use an image stored on `CA-DC-01`.

The wallpaper UNC path used in the completed lab was:

```text
\\CA-DC-01\NrivasTech\Wallpaper\home.jpg.jpg
```

The wallpaper style was configured as `Center`.

![Desktop wallpaper policy](../screenshots/07-group-policy/04-wallpaper-policy-setting.png)

## Wallpaper File Permissions

The affected domain user required permission to read both the shared folder and the image file.

The wallpaper image was stored locally on the server at:

```text
C:\Shares\NrivasTech\Wallpaper\home.jpg.jpg
```

Laura was granted the following NTFS permissions:

- Read and execute
- Read

The user was not granted Modify, Write, or Full Control permissions.

![Wallpaper file permissions](../screenshots/07-group-policy/05-wallpaper-file-permissions.png)

These permissions allowed Windows to read and display the image without granting the user unnecessary permission to modify the shared file.

## Client-Side Wallpaper Result

After the Group Policy setting was applied and the domain user signed into Windows 11, the configured wallpaper appeared on the desktop.

The Windows Personalization settings also displayed a message stating that some settings were managed by the organization.

The background controls were unavailable to the user, confirming that the desktop background was centrally managed.

![Wallpaper applied to Windows 11](../screenshots/07-group-policy/06-wallpaper-applied.png)

## User-Interface Restriction Testing

Group Policy Administrative Templates were also used to test a Windows user-interface restriction.

The following policy was enabled:

```text
Remove and prevent access to the Shut Down, Restart, Sleep, and Hibernate commands
```

This policy removes the power commands from the Start menu and Windows security screen for affected users.

The screenshot shows the enabled policy on `CA-DC-01` and the resulting Windows 11 Start menu, where the normal shutdown and restart options were unavailable.

![User-interface restriction and client result](../screenshots/07-group-policy/07-user-interface-restriction-policy.png)

This restriction was configured as a controlled lab test to demonstrate how Group Policy can limit user access to selected Windows features.

## Policy Verification

The following command was run from the Windows 11 domain client:

```cmd
gpresult /r
```

The output displayed the Resultant Set of Policy information for the signed-in computer and domain user.

The command confirmed that Group Policy information was being received from the `nrivastech.com` domain.

![Group Policy result verification](../screenshots/07-group-policy/09-gpresult-verification.png)

## Troubleshooting

The desktop wallpaper initially required verification of several related settings.

I reviewed:

1. The wallpaper policy status
2. The UNC path entered in the policy
3. The image filename and extension
4. Share access to the wallpaper folder
5. NTFS read permissions on the image
6. Whether the user was within the policy’s scope
7. Whether the policy appeared in `gpresult /r`
8. Whether signing out and signing back in refreshed the user policy

The wallpaper applied successfully after the domain user had permission to read the image through the network path.

## Verification

The Group Policy configuration was verified by confirming that:

- The password policy displayed the configured values
- The account-lockout policy used a threshold of three invalid attempts
- The wallpaper policy was enabled
- The wallpaper UNC path pointed to the shared image
- The domain user had read permission on the wallpaper file
- The wallpaper appeared on the Windows 11 client
- Windows indicated that the background was managed by the organization
- The shutdown and restart commands were removed from the Start menu
- `gpresult /r` displayed domain policy information

## Skills Demonstrated

- Group Policy Management
- Domain password-policy configuration
- Account-lockout policy configuration
- Administrative Template configuration
- UNC-based wallpaper deployment
- Shared-file permission troubleshooting
- Windows user-interface restrictions
- Client-side policy verification
- Resultant Set of Policy analysis with `gpresult`

## Result

Group Policy successfully applied centralized password, account-lockout, desktop, and user-interface settings to the Windows 11 domain client.

The tests demonstrated how settings configured on the domain controller can affect domain users and how policy application can be verified from a managed workstation.

The next section documents simulated help desk incidents that were reproduced, investigated, resolved, and recorded in Jira Service Management.
