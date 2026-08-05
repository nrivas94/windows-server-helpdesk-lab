# Windows Server Help Desk Homelab

A hands-on Windows IT support environment built in Oracle VirtualBox to practice Active Directory administration, Windows domain support, Group Policy, file permissions, ticket documentation, and endpoint management.

This project simulates common Tier 1 help desk and junior systems-support responsibilities using Windows Server 2022, Windows 11 Pro, Jira Service Management, and Action1.

## Project Highlights

- Built a two-VM Windows domain environment in Oracle VirtualBox
- Promoted Windows Server 2022 as the `CA-DC-01` domain controller
- Configured Active Directory Domain Services and internal DNS
- Joined a Windows 11 Pro workstation to the `nrivastech.com` domain
- Managed domain users, security groups, password settings, and account restrictions
- Configured shared folders, NTFS permissions, share permissions, and mapped drives
- Applied password, account-lockout, wallpaper, and user-interface settings through Group Policy
- Reproduced and resolved four common help desk incidents
- Documented incidents through Jira Service Management
- Reviewed endpoint inventory, Windows updates, and patch history through Action1
- Configured Action1 Active Directory discovery and agent deployment

## Technologies Used

| Category | Technology |
|---|---|
| Virtualization | Oracle VirtualBox |
| Server | Windows Server 2022 |
| Client | Windows 11 Pro |
| Directory services | Active Directory Domain Services |
| Name resolution | Windows DNS |
| Centralized management | Group Policy |
| File services | Windows file sharing and NTFS permissions |
| Ticketing | Jira Service Management |
| Endpoint management | Action1 |
| Documentation | GitHub Markdown |

## Lab Environment

| Component | Configuration |
|---|---|
| Active Directory domain | `nrivastech.com` |
| Domain controller | `CA-DC-01` |
| Domain controller IP | `10.1.10.2` |
| Client computer | `Desktop01` |
| Client IP | `10.1.10.3` |
| Preferred DNS server | `10.1.10.2` |
| Server operating system | Windows Server 2022 |
| Client operating system | Windows 11 Pro |
| Primary network | VirtualBox host-only network |
| Managed endpoints | 2 |

The virtual machines normally operate on an isolated host-only network. Temporary internet access was enabled when cloud communication was required for Action1.

## Architecture

```mermaid
flowchart TB
    HOST["Host Computer<br/>Oracle VirtualBox"]

    NET["VirtualBox Host-Only Network"]

    SERVER["CA-DC-01<br/>Windows Server 2022<br/>10.1.10.2"]
    CLIENT["Desktop01<br/>Windows 11 Pro<br/>10.1.10.3"]

    AD["Active Directory<br/>nrivastech.com"]
    DNS["DNS"]
    GPO["Group Policy"]
    FILES["File Shares<br/>Personal, Tech, Wallpaper"]
    DEPLOYER["Action1 Deployer"]

    USERS["Domain Users<br/>Laura and Bob"]
    DRIVES["Mapped Drives<br/>P: and Z:"]

    JIRA["Jira Service Management"]
    ACTION1["Action1 Cloud"]

    HOST --> NET
    NET --> SERVER
    NET --> CLIENT

    SERVER --> AD
    SERVER --> DNS
    SERVER --> GPO
    SERVER --> FILES
    SERVER --> DEPLOYER

    AD --> CLIENT
    DNS --> CLIENT
    GPO --> CLIENT
    FILES --> DRIVES
    USERS --> CLIENT

    DEPLOYER -. Temporary internet .-> ACTION1
    CLIENT -. Action1 agent .-> ACTION1
    JIRA -. Incident documentation .-> USERS
```

## Core Technical Work

### Active Directory and DNS

Windows Server 2022 was configured as the first domain controller for the `nrivastech.com` forest.

The completed environment includes:

- Active Directory Domain Services
- Internal DNS
- Domain users and security groups
- A dedicated `Lab Users` organizational unit
- A domain-joined Windows 11 workstation
- Centralized authentication through `CA-DC-01`

### Windows 11 Domain Integration

The Windows 11 Pro client was configured with a static IP address and assigned `CA-DC-01` as its preferred DNS server.

Domain integration was verified using:

```cmd
ping CA-DC-01
nslookup nrivastech.com
whoami
echo %logonserver%
```

### Account Administration

The lab included hands-on testing of:

- User account properties
- Account enabling and disabling
- Password resets
- Password changes at next logon
- Account expiration
- Logon-hour restrictions
- Account lockouts and recovery

### File Sharing and Permissions

Windows file services were configured and tested using:

- Shared folders
- Share-level permissions
- NTFS permissions
- Active Directory security groups
- Authorized and unauthorized access testing
- Personal and department network drives
- Command-line verification with `net use`

### Group Policy

Group Policy was used to configure and test:

- Domain password settings
- Account-lockout settings
- Desktop wallpaper deployment
- Wallpaper file permissions
- Prevention of desktop-background changes
- Removal of shutdown and restart controls
- Client-side verification with `gpresult /r`

### Ticketing and Troubleshooting

Four simulated incidents were created and resolved through Jira Service Management.

| Ticket | Incident | Root cause | Resolution |
|---|---|---|---|
| `SUP-1` | User unable to sign in after repeated password attempts | Account reached the lockout threshold | Unlocked account and required a password change |
| `SUP-2` | User received an account-disabled message | Active Directory account was disabled | Re-enabled the account and verified authentication |
| `SUP-3` | User received Access Denied on the Personal share | User was missing from share-level permissions | Restored Read and Change access |
| `SUP-4` | Personal `P:` drive was missing | Active Directory home-drive mapping was removed | Restored the drive letter and UNC path |

Each ticket included:

- User-reported symptoms
- Initial triage
- Investigation notes
- Root-cause identification
- Corrective actions
- Client-side verification
- Resolution summary

### Action1 Endpoint Management

Action1 was used to review and manage the two Windows endpoints.

The documented activities include:

- Endpoint registration
- Endpoint status review
- Hardware inventory
- Software inventory
- Installed Windows update reporting
- Completed patch-automation history
- Active Directory computer discovery
- Agent deployment through `CA-DC-01`

## Selected Project Evidence

<table>
<tr>
<td width="50%">

<img src="screenshots/03-active-directory-setup/active-directory-domain-tree.png" alt="Active Directory domain structure">

</td>
<td width="50%">

<img src="screenshots/04-windows-11-domain-join/06-domain-user-login-verification.png" alt="Domain user authentication verification">

</td>
</tr>
<tr>
<td align="center"><strong>Active Directory domain structure</strong></td>
<td align="center"><strong>Domain user authentication verification</strong></td>
</tr>
<tr>
<td width="50%">

<img src="screenshots/08-helpdesk-scenarios/15-jira-sup1-ticket-resolved.png" alt="Resolved Jira help desk ticket">

</td>
<td width="50%">

<img src="screenshots/09-action1-patch-management/04-completed-patch-deployment.png" alt="Completed Action1 patch deployment">

</td>
</tr>
<tr>
<td align="center"><strong>Resolved Jira help desk incident</strong></td>
<td align="center"><strong>Completed Action1 patch automation</strong></td>
</tr>
</table>

## Documentation

| Section | Description |
|---|---|
| [01 — Project Planning](docs/01-project-planning.md) | Project goals, scope, network design, and success criteria |
| [02 — Virtual Machine Setup](docs/02-virtual-machine-setup.md) | Windows Server and Windows 11 VM deployment |
| [03 — Active Directory Setup](docs/03-active-directory-setup.md) | AD DS, DNS, domain creation, and verification |
| [04 — Windows 11 Domain Join](docs/04-windows-11-domain-join.md) | Client networking, DNS testing, domain join, and authentication |
| [05 — Account Management](docs/05-account-management.md) | User administration and authentication restrictions |
| [06 — File Sharing and Permissions](docs/06-file-sharing-and-permissions.md) | Shares, NTFS permissions, security groups, and mapped drives |
| [07 — Group Policy](docs/07-group-policy.md) | Password settings, lockout policy, wallpaper, and restrictions |
| [08 — Help Desk Scenarios](docs/08-helpdesk-scenarios.md) | Four Jira incidents with root causes and resolutions |
| [09 — Action1 Patch Management](docs/09-action1-patch-management.md) | Endpoint inventory, update reporting, patch history, and deployment |

## Troubleshooting Methodology

A consistent process was used throughout the lab:

1. Identify the affected user, device, or resource.
2. Reproduce the reported problem.
3. Verify network and domain connectivity.
4. Review the relevant Active Directory, policy, or permission setting.
5. Confirm the root cause before making changes.
6. Apply the least disruptive corrective action.
7. Retest from the Windows 11 client.
8. Verify the result with commands or client-side behavior.
9. Document the investigation and resolution.

## Skills Demonstrated

- Windows Server 2022 administration
- Windows 11 support
- Active Directory Domain Services
- DNS configuration and troubleshooting
- Domain-joined workstation administration
- User and security-group management
- Password and account-lockout policies
- Group Policy Management
- Share and NTFS permissions
- Mapped network drives
- Account-access troubleshooting
- Root-cause analysis
- Jira Service Management
- Incident documentation
- Action1 endpoint management
- Patch and inventory reporting
- Technical documentation

## Production Considerations

This project is a controlled homelab rather than a production business environment.

In a larger organization, I would improve the design by:

- Deploying more than one domain controller for redundancy
- Using dedicated organizational units for users and workstations
- Assigning resource access through security groups instead of individual accounts
- Separating user-interface policies into dedicated GPOs
- Testing patches with a pilot group before broad deployment
- Scheduling updates during approved maintenance windows
- Implementing backup and recovery procedures
- Adding centralized monitoring and alerting
- Maintaining formal change and access-control records

## Result

The completed homelab demonstrates the ability to build, administer, troubleshoot, verify, and document a small Windows domain environment.

The project combines infrastructure configuration with realistic end-user support tasks, including account recovery, permission troubleshooting, mapped-drive restoration, ticket documentation, and endpoint-management reporting.

## Disclaimer

AI was used for creating the architecture diagram in this document, assisting with markdown language, grammatical mistakes, and re-phrasing. The content of this project was completed solely hands-on and authentically by Noel Rivas. I'm happy to answer any questions about this project.
