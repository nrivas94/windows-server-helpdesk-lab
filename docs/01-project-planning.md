\# Project Planning



\## Project Overview



This project documents the design, deployment, administration, and troubleshooting of a virtualized Windows help desk environment.



The lab simulates common entry-level IT support responsibilities using Windows Server 2022, Windows 11 Pro, Active Directory Domain Services, DNS, Group Policy, shared-folder permissions, Jira Service Management, and Action1 endpoint management.



The environment was built in Oracle VirtualBox and designed to provide hands-on practice with both infrastructure configuration and end-user support scenarios.



\## Project Goals



The primary goal was to create a small Windows domain environment that could be used to practice realistic help desk and junior systems-administration tasks.



The project was designed to demonstrate the ability to:



\- Build and configure Windows virtual machines

\- Install and administer Active Directory Domain Services

\- Configure internal DNS and static IP addressing

\- Join a Windows workstation to a domain

\- Create and manage domain users and security groups

\- Troubleshoot account authentication problems

\- Configure shared folders and network drives

\- Apply centralized settings through Group Policy

\- Document incidents in Jira Service Management

\- Review endpoint inventory and patch activity through Action1



\## Lab Environment



| Component | Configuration |

|---|---|

| Hypervisor | Oracle VirtualBox 7.1.8 |

| Server operating system | Windows Server 2022 |

| Client operating system | Windows 11 Pro |

| Domain controller | `CA-DC-01` |

| Client computer | `Desktop01` |

| Active Directory domain | `nrivastech.com` |

| Server IP address | `10.1.10.2` |

| Client IP address | `10.1.10.3` |

| Default gateway | `10.1.10.1` |

| Preferred DNS server | `10.1.10.2` |

| Primary lab network | VirtualBox host-only network |

| Ticketing platform | Jira Service Management |

| Endpoint-management platform | Action1 |



\## Project Scope



The project includes the following technical areas:



1\. Virtual-machine creation and operating-system installation

2\. Windows Server configuration

3\. Active Directory and DNS deployment

4\. Windows 11 domain integration

5\. Active Directory account management

6\. File sharing and permission administration

7\. Group Policy configuration

8\. Simulated help desk incident troubleshooting

9\. Endpoint inventory and patch-management reporting



\## Network Design



The primary lab environment uses a VirtualBox host-only network.



This allows the Windows Server and Windows 11 virtual machines to communicate with each other while remaining isolated from the public internet during normal lab operation.



Temporary internet access was enabled when required for cloud-based tools such as Action1.



The domain controller provides internal DNS services for the `nrivastech.com` domain. The Windows 11 client uses the domain controller at `10.1.10.2` as its preferred DNS server.



\## Documentation Approach



The technical environment was originally completed before the portfolio documentation was created.



As a result, many screenshots show the completed configuration and current-state verification rather than every original installation wizard.



Where appropriate, troubleshooting scenarios were reproduced in the controlled lab so that the problem, diagnosis, corrective action, and successful verification could be documented.



\## Success Criteria



The project would be considered successful when:



\- The Windows Server VM was functioning as a domain controller

\- The Windows 11 client could join the domain

\- Domain users could authenticate from the client

\- DNS could resolve internal domain resources

\- Account restrictions and lockouts could be reproduced and resolved

\- Authorized users could access protected shared folders

\- Unauthorized users were denied access

\- Group Policy settings applied to the domain client

\- Help desk incidents were documented and resolved in Jira

\- Action1 displayed endpoint, inventory, and patch information



\## Final Outcome



The completed environment provides a functional Windows help desk homelab that can be used to practice Active Directory administration, Windows troubleshooting, access management, ticket documentation, Group Policy, and endpoint-management workflows.

