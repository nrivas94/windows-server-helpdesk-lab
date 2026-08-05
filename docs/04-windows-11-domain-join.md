\# Windows 11 Domain Join



\## Overview



This section documents the configuration of the Windows 11 client and its integration with the `nrivastech.com` Active Directory domain.



The client was configured with a static IP address, assigned the domain controller as its DNS server, joined to the domain, and tested using a domain user account.



Because this lab was completed before the portfolio documentation was created, the screenshots show the current working configuration rather than every original installation step.



\## Objectives



\- Verify the Windows 11 edition

\- Configure the client computer name

\- Configure static IPv4 and DNS settings

\- Test communication with the domain controller

\- Join the client to the Active Directory domain

\- Confirm the client computer object in Active Directory

\- Sign in using a domain user account

\- Verify the authenticating domain controller

\- Test Remote Desktop connectivity



\## Windows 11 Client Configuration



Client Computer Name: Desktop01

OS: Windows 11 Pro

Client IP address: 10.1.10.3

Subnet Mask: 255.0.0.0

Default Gateway: 10.1.10.1

Preferred DNS Server: 10.1.10.2

Active Directory Domain: nrivastech.com

Domain Controller: CA-DC-01



Windows 11 Pro was used because Windows 11 Home does not support joining an on-premises Active Directory domain.



!\[Windows 11 client information]windows-server-helpdesk-lab\\screenshots\\04-windows-11-domain-join\\01-windows11-client-information.png



\## Network Configuration



The Windows 11 client was assigned a static IPv4 address on the same virtual network as the domain controller.



The preferred DNS server was configured as `10.1.10.2`, which is the IP address of `CA-DC-01`. This allows the client to locate Active Directory services and resolve the `nrivastech.com` domain.



!\[Windows 11 client network configuration]windows-server-helpdesk-lab\\screenshots\\04-windows-11-domain-join\\02-client-network-configuration.png



\## Connectivity Testing



Before joining the domain, I verified that the client could communicate with the domain controller and resolve the Active Directory domain.



Commands used included:



```cmd

ping 10.1.10.2

ping CA-DC-01

nslookup nrivastech.com

