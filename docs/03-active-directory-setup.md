\# Active Directory Setup



\## Overview



This section documents the configuration and verification of Active Directory Domain Services in the Windows Server 2022 help desk lab.



The server functions as the primary domain controller and provides centralized authentication, domain management, and DNS services for the Windows 11 client environment.



Because this lab was originally completed before portfolio documentation began, the screenshots in this section show the completed configuration and current-state verification rather than each installation step.



\## Server Configuration


Server Name: CA-DC-01

Server IP address: 10.1.10.2

Active Directory role: Active Directory Domain Services

DNS Role: DNS Server

Domain Name: nrivastech.com



\## Active Directory Domain Services



The Active Directory Domain Services role was installed using Server Manager. After installation, the server was promoted to the first domain controller in a new forest.



Active Directory provides centralized management for:



User accounts

Computers

Security groups

Organizational Units (OUs)

Authentication and access control



!\[Active Directory Installation]windows-server-helpdesk-lab\\screenshots\\03-active-directory-setup\\server-manager-ad-ds



\## Domain Structure



Domain Structure



After promotion and restart, Active Directory Users and Computers was used to confirm successful domain creation.



Default containers include:



Builtin

Computers

Domain Controllers

Users



!\[Domain Structure Confirmation]windows-server-helpdesk-lab\\screenshots\\03-active-directory-setup\\active-directory-domain-tree



\## Domain Controller Verification



The server CA-DC-01 appears in the Domain Controllers OU, confirming it is successfully promoted and functioning as a domain controller.



!\[Domain Controller Verification]windows-server-helpdesk-lab\\screenshots\\03-active-directory-setup\\domain-controller-odject



\## Verification



The following commands and tools were used to confirm proper configuration:



\-Server identity

\-Network configuration

\-domain membership



Commands used:

\-hostname

\-whoami

\-ipconfig



!\[Verification]windows-server-helpdesk-lab\\screenshots\\03-active-directory-setup\\verification-commands



!\[Verification]windows-server-helpdesk-lab\\screenshots\\03-active-directory-setup\\server-name-and-domain



