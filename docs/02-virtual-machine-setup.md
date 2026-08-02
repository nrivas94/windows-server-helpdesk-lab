\# Virtual Machine Setup



\## Overview

This section documents the creation of the Windows Server 2022 and Windows 11 virtual machines used in the help desk lab.

## Software Used

\-Oracle VirtualBox Version 7.1.8
-Windows Server 2022 Evaluation

\-Windows 11 Pro



\## Windows Server 2022 VM Configuration

VM Name: CA-DC-01
OS: Windows Server 2022
Processors: 2
Memory: 8gb RAM
Storage: 50gb dynamically allocated



The server was installed using the Windows Server 2022 Desktop Experience edition. Desktop Experience was selected because the lab uses graphical administrative tools such as Server Manager, Active Directory Users and Computers, and Group Policy Management.

!\[Windows Server VM settings]windows-server-helpdesk-lab\\screenshots\\02-virtual-machine-setup\\server-2022-desktop-experience



\## Windows Server Installation

The Windows Server 2022 ISO was mounted to the virtual optical drive. A custom installation was performed using the available virtual disk.



After installation, I created the local Administrator password and confirmed that the server successfully loaded into the Windows Server desktop.



\## Windows 11 VM Configuration



VM Name: Desktop01

OS: Windows 11 Pro

Processors: 2

Memory: 4gb RAM

Storage: 50gb dynamically allocated



Windows 11 Pro was selected because Windows 11 Home cannot join an on-premises Active Directory domain.



\## Verification



I verified that both virtual machines started successfully and that the installed operating systems were functional.



Verification included:



\- Confirming both VMs appeared in VirtualBox

\- Signing in to Windows Server 2022

\- Signing in to Windows 11 Pro

\- Confirming the correct Windows editions

\- Confirming the configured CPU and memory allocations



!\[Completed Windows Server installation]windows-server-helpdesk-lab\\screenshots\\02-virtual-machine-setup\\server-2022-install-complete



!\[Completed Windows 11 Pro installation]windows-server-helpdesk-lab\\screenshots\\02-virtual-machine-setup\\windows11-install-complete

