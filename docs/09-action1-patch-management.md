# Action1 Endpoint and Patch Management

## Overview

This section documents the use of Action1 for endpoint visibility, patch management, inventory reporting, and Active Directory-based agent deployment within the NRivasTech Windows Server homelab.

Action1 was used to manage the Windows Server 2022 domain controller and Windows 11 domain workstation. The platform provided centralized information about endpoint status, installed software, hardware inventory, Windows updates, and previous patch-deployment activity.

The lab normally uses an isolated VirtualBox host-only network. Because that network does not provide internet access, the virtual machines may appear offline in the Action1 cloud console during normal lab use.

Temporary internet access was provided when cloud communication was required, including verification of the Action1 Deployer running on the domain controller.

## Objectives

- Register the Windows Server and Windows 11 endpoints with Action1
- Review endpoint status and system information
- Examine a previously completed patch deployment
- Review hardware and software inventory
- Examine installed Windows update information
- Distinguish between live and cached endpoint data
- Configure Active Directory computer discovery
- Deploy Action1 agents through the domain controller
- Document the limitations of an isolated lab network

## Lab Environment

| Component | Configuration |
|---|---|
| Endpoint-management platform | Action1 |
| Active Directory domain | `nrivastech.com` |
| Domain controller | `CA-DC-01` |
| Server operating system | Windows Server 2022 |
| Client computer | `Desktop01` |
| Client operating system | Windows 11 Pro |
| Managed endpoints | 2 |
| Hypervisor | Oracle VirtualBox |
| Normal lab network | Isolated VirtualBox host-only network |
| Internet access | Temporarily enabled when cloud communication was required |

## Action1 Dashboard

The Action1 dashboard provided a centralized overview of the registered endpoints and their management status.

Because the virtual machines normally operate on an isolated VirtualBox host-only network, they may appear offline when they cannot communicate with the Action1 cloud service.

The endpoints remain registered in the console, but they cannot submit live status information, refresh inventory, or receive new cloud-initiated actions until internet connectivity is restored.

![Action1 dashboard](../screenshots/09-action1-patch-management/01-action1-dashboard.png)

## Managed Endpoints

The Windows Server 2022 domain controller and Windows 11 workstation were registered as managed Action1 endpoints.

The endpoint list provided information such as:

- Computer name
- Operating system
- Connection status
- Last reported activity
- Agent status
- Available endpoint-management actions

![Managed Action1 endpoints](../screenshots/09-action1-patch-management/02-managed-endpoints.png)

An offline status in this environment does not necessarily indicate an agent failure. It generally reflects the intentional lack of internet access on the isolated lab network.

## Endpoint Details

I reviewed the details of the managed Windows 11 endpoint to confirm that Action1 had collected and retained system information.

The endpoint page included information about the computer, operating system, Action1 agent, and previous reporting activity.

![Windows 11 endpoint details](../screenshots/09-action1-patch-management/03-windows11-endpoint-details.png)

Because the endpoint was not connected to the internet during normal lab use, some displayed information represented data collected during an earlier online session.

## Completed Patch Deployment

A previously completed patch deployment was reviewed through the Action1 **Automation History** page.

The automation targeted:

```text
CA-DC-01.nrivastech.com
```

The deployment included cumulative updates for Microsoft .NET Framework.

Action1 displayed:

- The deployment name
- The targeted endpoint
- The start time
- The finish time
- A final automation status of **Completed**

The deployment started on July 25, 2026, at 5:31 PM and finished at 7:28 PM.

Because this deployment had already been performed during the original lab, I used the existing automation history rather than initiating another update solely for portfolio documentation.

![Completed Action1 patch deployment](../screenshots/09-action1-patch-management/04-completed-patch-deployment.png)

The screenshot confirms that the automation completed. It does not independently document every original deployment option, such as reboot behavior or timeout configuration.

## Hardware Inventory

Action1 provides separate built-in reports for different hardware categories rather than one page containing every hardware field.

I reviewed the available hardware inventory information, which included report categories for:

- Disk drives
- Firmware
- Hardware manufacturers
- Hardware summaries
- Installed printers
- Monitors
- Motherboards
- Physical memory
- Processors
- Storage controllers

![Action1 hardware inventory](../screenshots/09-action1-patch-management/05-hardware-inventory.png)

These reports allow a support technician to review endpoint specifications without physically accessing the computer.

## Software Inventory

Action1 collected installed-application information from the managed endpoints.

The software inventory can be used to identify:

- Installed applications
- Application versions
- Unsupported or outdated software
- Applications associated with support incidents
- Software requiring updates or removal

![Action1 software inventory](../screenshots/09-action1-patch-management/06-software-inventory.png)

Because the endpoints were not live during portfolio documentation, some information represented previously collected inventory rather than a current real-time scan.

## Installed Windows Updates Report

I reviewed Action1’s built-in **Installed Windows Updates** report under:

```text
Built-in Reports
→ Patch Management
→ Installed Windows Updates
```

The report displayed previously collected update information, including:

- Update names
- KB numbers
- Security severity
- Update type
- Associated CVE identifiers
- Endpoint detail counts

The report was configured to use **Live and Cached** responses.

Because the lab endpoints were offline on the isolated network during portfolio documentation, Action1 displayed cached update information collected while the endpoints were previously communicating with the platform.

![Installed Windows updates report](../screenshots/09-action1-patch-management/07-action1-built-in-report.png)

The report demonstrates how Action1 can retain update and inventory information for review even when a managed endpoint is temporarily offline.

## Active Directory Agent Deployment

Action1 Deployer was configured on `CA-DC-01` to automatically discover computers within the Active Directory environment and deploy the Action1 agent.

Temporary internet access was provided to the server so that the Action1 Deployer could communicate with the Action1 cloud platform.

The Agent Deployment console confirmed that:

- Active Directory discovery was configured
- Action1 Deployer was running on `CA-DC-01.nrivastech.com`
- Two Action1 agents had been deployed

![Action1 Active Directory agent deployment](../screenshots/09-action1-patch-management/08-active-directory-connector.png)

This provided evidence that the domain controller had been configured as the Action1 deployment system and had successfully deployed agents to the lab endpoints.

No domain passwords, administrative credentials, deployment secrets, or private installer links are included in the repository.

## Patch-Management Workflow

The completed lab demonstrated the following general endpoint-management workflow:

1. Register or deploy the Action1 agent.
2. Confirm that the endpoint appears in the management console.
3. Review endpoint and operating-system information.
4. Review update or inventory data.
5. Select an appropriate update for deployment.
6. Target the correct endpoint.
7. Monitor the automation through Action1 history.
8. Review the final automation status.
9. Use built-in reports to review installed updates and inventory.
10. Retain documentation of completed management activity.

## Production Considerations

A larger production environment would require a controlled patch-management process.

A typical deployment plan would include:

1. Review the update and affected systems.
2. Test the update on a limited pilot group.
3. Monitor pilot systems for unexpected problems.
4. Schedule wider deployment during an approved maintenance window.
5. Notify users when a restart may be required.
6. Deploy the update in controlled stages.
7. Review unsuccessful deployments individually.
8. Verify endpoint status after deployment.
9. Generate compliance and audit reports.
10. Document exceptions and unresolved issues.

The NRivasTech environment contains only two virtual endpoints, but the same staged-deployment principles would apply in a larger organization.

## Troubleshooting Considerations

### Endpoint Appears Offline

I verified whether the virtual machine was powered on and whether internet access was available.

In this lab, the most common reason for an offline Action1 status was the intentional use of an isolated VirtualBox host-only network.

### Endpoint Information Is Not Current

When an endpoint cannot reach the Action1 cloud service, the console may display cached information collected during an earlier online session.

Temporary internet access can be restored when a current inventory refresh or cloud action is required.

### Patch Automation Takes a Long Time

Patch deployments may require time to download updates, install them, and complete any required system operations.

Rather than initiating an unnecessary second deployment, I reviewed the completed automation already recorded in Action1 history.

### Active Directory Deployer Cannot Communicate with Action1

The domain controller requires internet access to communicate with the Action1 cloud service.

Temporary internet connectivity was enabled to verify that the deployer was running and that Active Directory discovery remained configured.

## Security and Operational Practices

The following practices were followed or considered:

- Avoid exposing Action1 credentials in screenshots
- Avoid exposing domain-administrator passwords
- Crop browser URLs containing organization identifiers
- Use temporary internet access only when required
- Avoid deploying unnecessary updates solely for documentation
- Review existing automation history when it provides adequate evidence
- Verify whether report data is live or cached
- Test patches before broad production deployment
- Schedule disruptive updates during low-impact periods
- Document endpoint-management activity and final results

## Skills Demonstrated

This portion of the project demonstrates experience with:

- Action1 endpoint management
- Windows agent deployment
- Active Directory computer discovery
- Cloud-based endpoint administration
- Patch automation history
- Windows update reporting
- Hardware inventory
- Software inventory
- Cached versus live endpoint data
- Isolated network troubleshooting
- Endpoint-management documentation

## Result

Action1 provided centralized visibility into the Windows Server 2022 and Windows 11 lab endpoints.

The project demonstrated the ability to:

- Register Windows endpoints
- Review endpoint status
- Examine hardware and software inventory
- Review a completed patch deployment
- Review installed Windows updates and associated KB information
- Distinguish cached information from live endpoint data
- Configure Active Directory discovery
- Deploy agents through the domain controller
- Document cloud-management limitations within an isolated homelab

This completed the endpoint-management and patch-management portion of the NRivasTech Windows Server Help Desk Homelab.
