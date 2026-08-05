# File Sharing and Permissions

## Overview

This section documents the creation and administration of shared folders in the Windows Server 2022 help desk environment.

The lab demonstrates share permissions, NTFS permissions, Active Directory security groups, mapped network drives, access testing, and user-specific network folders.

Because the environment was completed before the portfolio documentation was created, the screenshots show the current working configuration and reproduced access tests.

## Objectives

- Create shared folders on the Windows Server
- Configure share-level permissions
- Configure NTFS security permissions
- Remove unnecessary broad access
- Assign access through Active Directory security groups
- Apply the principle of least privilege
- Test authorized and unauthorized access
- Map shared folders as network drives
- Verify mapped drives through the command line

## Shared-Folder Configuration

Several shared folders were created on `CA-DC-01` to provide centralized storage for authorized domain users.

The main folder documented in this section is the `Personal` share.

| Setting | Configuration |
|---|---|
| File server | `CA-DC-01` |
| Shared folder name | `Personal` |
| Local folder path | `C:\Shares\NrivasTech\Personal` |
| UNC path | `\\CA-DC-01\Personal` |
| Authorized security group | `Personal` |
| Access level | Read and Change |
| Mapped drive letter | `P:` |

The server also contained additional shares used elsewhere in the lab, including `NrivasTech`, `Tech`, and `Wallpaper`.

![Configured server shares](../screenshots/06-file-sharing-and-permissions/01-server-shares.png)

## Share Permissions

Share-level permissions control whether users can access a shared folder across the network.

The default broad access was removed from the `Personal` share.

During the lab, Laura and Bob were directly assigned the following share permissions:

- Read
- Change

The Administrators group retained administrative access.

Full Control was not granted to the regular domain users.

![Personal share permissions](../screenshots/06-file-sharing-and-permissions/02-share-permissions.png)

Direct user permissions were used during the troubleshooting scenarios to demonstrate how removing and restoring access affects the user.

In a production environment, share permissions would normally be assigned to an Active Directory security group rather than to individual users. This makes access easier to manage, audit, and remove.

## NTFS Permissions

NTFS permissions were configured through the folder’s Security properties.

The `Personal` Active Directory security group was granted the permissions required to read, create, edit, and delete files within the folder.

The group received:

- Modify
- Read and execute
- List folder contents
- Read
- Write

Regular users were not granted Full Control.

![NTFS security permissions](../screenshots/06-file-sharing-and-permissions/03-ntfs-permissions.png)

When both share and NTFS permissions apply, the user’s effective access is determined by the most restrictive combination of the two permission sets.

## Security-Group-Based Access

The `Personal` security group was created in Active Directory and used to organize users who required access to the Personal folder.

The group contained the following test users:

- Bob
- Laura Valdez

![Personal security-group membership](../screenshots/06-file-sharing-and-permissions/04-personal-security-group-memebers.png)

Using a security group allows administrators to manage access by changing group membership rather than repeatedly editing NTFS permissions for each individual user.

## Authorized Access Test

I signed into the Windows 11 domain client with an authorized user account.

The user successfully opened the Personal shared folder through its UNC path:

```text
\\CA-DC-01\Personal
```

The user was able to access the folder and work with files stored inside it.

![Authorized user accessing the Personal share](../screenshots/06-file-sharing-and-permissions/05-authortized-user-access.png)

## Unauthorized Access Test

I signed into the Windows 11 client with a user account that did not have the required permissions.

When the user attempted to open:

```text
\\CA-DC-01\Personal
```

Windows displayed a network error stating that the user did not have permission to access the folder.

![Unauthorized user denied access](../screenshots/06-file-sharing-and-permissions/06-unauthorized-access-denied.png)

This test confirmed that the folder permissions prevented unauthorized domain users from accessing the protected resource.

## Mapped Network Drives

The Personal share was mapped for Laura as the `P:` drive.

A separate Tech share was also mapped as the `Z:` drive.

Mapping the shares allows the user to access network resources through File Explorer without entering the full UNC path each time.

![Mapped network drives](../screenshots/06-file-sharing-and-permissions/07-mapped-network-drive.png)

## Command-Line Verification

The mapped network drives were verified from the Windows 11 client using:

```cmd
net use
```

The output confirmed the following mappings:

| Drive | Network path |
|---|---|
| `P:` | `\\CA-DC-01\Personal` |
| `Z:` | `\\CA-DC-01\Tech` |

![Mapped drive command verification](../screenshots/06-file-sharing-and-permissions/08-net-use-verification.png)

## Troubleshooting Process

When testing shared-folder access, I reviewed the following areas:

1. Verified that the user could communicate with `CA-DC-01`.
2. Confirmed that the UNC path was correct.
3. Reviewed the share-level permissions.
4. Reviewed the NTFS permissions.
5. Confirmed the user’s Active Directory group membership.
6. Tested access with an authorized account.
7. Tested access with an unauthorized account.
8. Verified the mapped drives with `net use`.
9. Signed the user out and back in after permission or group-membership changes when necessary.

## Security Considerations

The lab applied the principle of least privilege by granting users only the access required to use the shared folder.

Regular users were given Read and Change or Modify access rather than Full Control.

In a production environment, the preferred permission model would be:

```text
User account
→ Active Directory security group
→ Share and NTFS permissions
```

This group-based model simplifies access administration and reduces the need to assign permissions directly to individual users.

## Skills Demonstrated

- Windows Server file sharing
- Share-level permission configuration
- NTFS permission configuration
- Active Directory security-group administration
- Least-privilege access control
- Authorized and unauthorized access testing
- UNC path troubleshooting
- Network-drive mapping
- Command-line verification with `net use`

## Result

The Windows Server successfully provided restricted shared folders to the Windows 11 domain client.

Authorized users could access and modify the Personal share, while unauthorized users were denied access.

The `Personal` and `Tech` shares were also successfully mapped as network drives and verified through File Explorer and the `net use` command.

The next section documents Group Policy configuration, including password settings, account-lockout behavior, desktop wallpaper deployment, and Windows user-interface restrictions.
