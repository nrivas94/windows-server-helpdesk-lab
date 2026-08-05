# Active Directory Setup

## Overview

This section documents the configuration and verification of Active Directory Domain Services in the Windows Server 2022 help desk lab.

The server functions as the primary domain controller and provides centralized authentication, domain management, and DNS services for the Windows 11 client environment.

Because this lab was originally completed before portfolio documentation began, the screenshots in this section show the completed configuration and current-state verification rather than each installation step.

## Server Configuration

- **Server name:** `CA-DC-01`
- **Server IP address:** `10.1.10.2`
- **Active Directory role:** Active Directory Domain Services
- **DNS role:** DNS Server
- **Domain name:** `nrivastech.com`

## Active Directory Domain Services

The Active Directory Domain Services role was installed using Server Manager. After installation, the server was promoted to the first domain controller in a new forest.

Active Directory provides centralized management for:

- User accounts
- Computers
- Security groups
- Organizational Units
- Authentication and access control

![Active Directory Domain Services installed in Server Manager](../screenshots/03-active-directory-setup/server-manager-ad-ds.png)

## Domain Structure

After promotion and restart, Active Directory Users and Computers was used to confirm successful domain creation.

The domain structure contains default containers and organizational units, including:

- Builtin
- Computers
- Domain Controllers
- Users

The environment also contains the custom `Lab Users` organizational unit used to organize lab accounts and security groups.

![Active Directory domain structure](../screenshots/03-active-directory-setup/active-directory-domain-tree.png)

## Domain Controller Verification

The server `CA-DC-01` appears in the Domain Controllers organizational unit, confirming that it was successfully promoted and is recognized as a domain controller.

![Domain controller object in Active Directory](../screenshots/03-active-directory-setup/domain-controller-object.png)

## Configuration Verification

The following commands and tools were used to confirm the server configuration:

- Server identity
- Network configuration
- Signed-in domain account
- Domain membership

Commands used:

- `hostname`
- `whoami`
- `ipconfig`

The command output confirmed the server hostname, domain Administrator account, and static IPv4 configuration.

![Active Directory verification commands](../screenshots/03-active-directory-setup/verification-commands.png)

The Windows system information also confirmed that the server was named `CA-DC-01` and belonged to the `nrivastech.com` domain.

![Server name and domain verification](../screenshots/03-active-directory-setup/server-name-and-domain.png)

## Result

Active Directory Domain Services and DNS were successfully installed on `CA-DC-01`.

The server was promoted as the first domain controller for the `nrivastech.com` forest, and the completed domain structure was verified through Active Directory Users and Computers, Windows system information, and command-line tools.
