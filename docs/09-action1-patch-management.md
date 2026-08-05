\# Action1 Endpoint and Patch Management



\## Overview



This section documents the use of Action1 for endpoint visibility, patch management, inventory reporting, and Active Directory-based agent deployment within the NRivasTech Windows Server homelab.



Action1 was used to manage the Windows Server 2022 domain controller and Windows 11 domain workstation. The platform provided centralized information about endpoint status, installed software, hardware inventory, Windows updates, and previous patch-deployment activity.



The lab normally uses an isolated VirtualBox host-only network. Because that network does not provide internet access, the virtual machines may appear offline in the Action1 cloud console during normal lab use.



Temporary internet access was provided when cloud communication was required, including verification of the Action1 Deployer running on the domain controller.



\## Action1 Dashboard



The Action1 dashboard provided a centralized overview of the registered endpoints and their management status.



Because the virtual machines normally operate on an isolated VirtualBox host-only network, they may appear offline when they cannot communicate with the Action1 cloud service.



The endpoints remain registered in the console, but they cannot submit live status information, refresh inventory, or receive new cloud-initiated actions until internet connectivity is restored.



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\09-action1-patch-management\\01-action1-dashboard.png"



\## Managed Endpoints



The Windows Server 2022 domain controller and Windows 11 workstation were registered as managed Action1 endpoints.



The endpoint list provided information such as:



\- Computer name

\- Operating system

\- Connection status

\- Last reported activity

\- Agent status

\- Available endpoint-management actions



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\09-action1-patch-management\\02-managed-endpoints.png"



An offline status in this environment does not necessarily indicate an agent failure. It generally reflects the intentional lack of internet access on the isolated lab network.



\## Endpoint Details



I reviewed the details of a managed endpoint to confirm that Action1 had collected and retained system information.



The endpoint page included information about the computer, operating system, Action1 agent, and previous reporting activity.



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\09-action1-patch-management\\03-windows11-endpoint-details.png"



\## Completed Patch Deployment



A previously completed patch deployment was reviewed through the Action1 \*\*Automation History\*\* page.



The automation targeted:



CA-DC-01.nrivastech.com



The deployment included Microsoft .NET Framework cumulative updates.



Action1 displayed:



\- The deployment name

\- The targeted endpoint

\- The start time

\- The finish time

\- A final automation status of \*\*Completed\*\*



Because this deployment had already been performed during the original lab, I used the existing automation history rather than initiating another update solely for portfolio documentation.



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\09-action1-patch-management\\04-completed-patch-deployment.png"



The screenshot confirms that the automation completed. It does not independently document every original deployment option, such as reboot behavior or timeout configuration.



\## Hardware Inventory



Action1 provides separate built-in reports for different hardware categories rather than one page containing every hardware field.



I reviewed the \*\*Hardware Summary\*\* report, which consolidates important endpoint information such as:



\- Operating-system architecture

\- Processor information

\- Core and thread counts

\- Physical memory

\- Video hardware

\- Network hardware

\- Motherboard information



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\09-action1-patch-management\\05-hardware-inventory.png"



These reports allow a support technician to review endpoint specifications without physically accessing the computer.



\## Software Inventory



Action1 collected installed-application information from the managed endpoints.



The software inventory can be used to identify:



\- Installed applications

\- Application versions

\- Unsupported or outdated software

\- Applications associated with support incidents

\- Software requiring updates or removal



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\09-action1-patch-management\\06-software-inventory.png"



Because the endpoints were not live during portfolio documentation, some information may represent previously collected inventory rather than a current real-time scan.



\## Installed Windows Updates Report



I reviewed Action1’s built-in \*\*Installed Windows Updates\*\* report under:



Built-in Reports

\- Patch Management

\- Installed Windows Updates





The report displayed previously collected update information, including:



\- Update names

\- KB numbers

\- Security severity

\- Update type

\- Associated CVE identifiers

\- Endpoint detail counts



The report was configured to use \*\*Live and Cached\*\* responses.



Because the lab endpoints were offline on the isolated network during portfolio documentation, Action1 displayed cached update information collected while the endpoints were previously communicating with the platform.



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\09-action1-patch-management\\07-action1-built-in-report.png"



\## Active Directory Agent Deployment



Action1 Deployer was configured on `CA-DC-01` to automatically discover computers within the Active Directory environment and deploy the Action1 agent.



Temporary internet access was provided to the server so that the Action1 Deployer could communicate with the Action1 cloud platform.



The Agent Deployment console confirmed that:



\- Active Directory discovery was configured

\- Action1 Deployer was running on `CA-DC-01.nrivastech.com`

\- Two Action1 agents had been deployed



"D:\\GitHub Homelab\\windows-server-helpdesk-lab\\screenshots\\09-action1-patch-management\\08-active-directory-connector.png"



This provided evidence that the domain controller had been configured as the Action1 deployment system and had successfully deployed agents to the lab endpoints.



No domain passwords, administrative credentials, deployment secrets, or private installer links are included in the repository.



\## Patch-Management Workflow



The completed lab demonstrated the following general endpoint-management workflow:



1\. Register or deploy the Action1 agent.

2\. Confirm that the endpoint appears in the management console.

3\. Review endpoint and operating-system information.

4\. Review update or inventory data.

5\. Select an appropriate update for deployment.

6\. Target the correct endpoint.

7\. Monitor the automation through Action1 history.

8\. Review the final automation status.

9\. Use built-in reports to review installed updates and inventory.

10\. Retain documentation of completed management activity.





\## Skills Demonstrated



This portion of the project demonstrates experience with:



\- Action1 endpoint management

\- Windows agent deployment

\- Active Directory computer discovery

\- Cloud-based endpoint administration

\- Patch automation history

\- Windows update reporting

\- Hardware inventory

\- Software inventory

\- Cached versus live endpoint data

\- Isolated network troubleshooting

\- Endpoint-management documentation



