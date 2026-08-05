# Virtual Machine Setup

## Overview

This section documents the creation and initial configuration of the Windows Server 2022 and Windows 11 virtual machines used in the NRivasTech help desk lab.

Both virtual machines were created in Oracle VirtualBox and connected to the same host-only network. This allows the systems to communicate with each other while remaining isolated from the public internet during normal lab operation.

## Software Used

- Oracle VirtualBox 7.1.8
- Windows Server 2022 Evaluation
- Windows 11 Pro

## Virtual Machine Configuration

| Setting | Windows Server VM | Windows 11 VM |
|---|---|---|
| VirtualBox VM name | `Server 2022` | `Windows11` |
| Final computer name | `CA-DC-01` | `Desktop01` |
| Operating system | Windows Server 2022 | Windows 11 Pro |
| Architecture | 64-bit | 64-bit |
| Processors | 2 | 2 |
| Memory | 7,847 MB | 4,096 MB |
| Virtual disk | 50 GB | 80 GB |
| Network adapter | VirtualBox Host-Only Adapter | VirtualBox Host-Only Adapter |

The VirtualBox VM names identify the machines within the hypervisor. The final Windows computer names were configured later inside each operating system.

## Windows Server Virtual Machine

The Windows Server virtual machine was configured with two virtual processors, 7,847 MB of memory, and a 50 GB virtual disk.

Its network adapter was connected to the VirtualBox host-only network so the server could communicate with the Windows 11 client.

![Windows Server virtual machine resources](../screenshots/02-virtual-machine-setup/server-2022-vm-resources.png)

## Windows Server 2022 Installation

The Windows Server 2022 installation media was mounted to the virtual optical drive.

During installation, I selected `Windows Server 2022 Standard Evaluation (Desktop Experience)`.

Desktop Experience was selected because the lab uses graphical administrative tools such as:

- Server Manager
- Active Directory Users and Computers
- DNS Manager
- Group Policy Management
- File Explorer

![Windows Server 2022 Desktop Experience selection](../screenshots/02-virtual-machine-setup/server-2022-desktop-experience.png)

A custom installation was performed using the available 50 GB virtual disk.

After installation, I created the local Administrator password and confirmed that Windows Server loaded successfully.

![Completed Windows Server installation](../screenshots/02-virtual-machine-setup/server-2022-install-complete.png)

## Windows 11 Virtual Machine

The Windows 11 virtual machine was configured with two virtual processors, 4,096 MB of memory, and an 80 GB virtual disk.

The client was connected to the same VirtualBox host-only network as the Windows Server VM.

![Windows 11 virtual machine resources](../screenshots/02-virtual-machine-setup/windows11-vm-resources.png)

## Windows 11 Pro Installation

Windows 11 Pro was installed on the client virtual machine.

Windows 11 Pro was required because Windows 11 Home does not support joining a traditional on-premises Active Directory domain.

After installation, I confirmed that the operating system loaded successfully and was ready for network and domain configuration.

![Completed Windows 11 Pro installation](../screenshots/02-virtual-machine-setup/windows11-install-complete.png)

## Network Design

Both virtual machines were connected to the same VirtualBox host-only network.

This design provided:

- Communication between the domain controller and client
- Isolation from the public internet during normal lab operation
- A controlled environment for Active Directory and help desk testing
- Temporary internet access when cloud-based services such as Action1 required it

Static IP addressing and DNS configuration are documented in the following sections.

## Verification

I verified the initial virtual-machine deployment by confirming that:

- Both virtual machines appeared in Oracle VirtualBox
- Windows Server 2022 started successfully
- Windows 11 Pro started successfully
- The correct operating-system editions were installed
- The expected processor and memory resources were assigned
- Both systems used the same host-only network
- The virtual disks were attached correctly

## Result

The Windows Server 2022 and Windows 11 Pro virtual machines were successfully created and prepared for the remaining lab configuration.

The next phase involved configuring Windows Server as the `CA-DC-01` domain controller and deploying Active Directory Domain Services and DNS.
