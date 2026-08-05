# Help Desk Troubleshooting Scenarios

## Overview

This section documents four simulated help desk incidents completed within the NRivasTech Windows Server homelab.

The incidents were intentionally reproduced in a controlled environment using:

- Windows Server 2022
- Windows 11 Pro
- Active Directory Domain Services
- Shared folders and mapped drives
- Jira Service Management

Each incident was entered into Jira Service Management and moved through a basic support workflow:

```text
Open
→ Work in Progress
→ Resolved
```

For every ticket, I documented:

- The user-reported issue
- The affected user and device
- The troubleshooting performed
- The confirmed root cause
- The corrective action
- Successful client-side verification

Laura Valdez was used as the domain test account for these scenarios.

## Lab Environment

| Component | Configuration |
|---|---|
| Domain | `nrivastech.com` |
| Domain controller | `CA-DC-01` |
| Server operating system | Windows Server 2022 |
| Client operating system | Windows 11 Pro |
| Client computer | `Desktop01` |
| Test user | Laura Valdez |
| Ticketing platform | Jira Service Management |
| Shared resource | `\\CA-DC-01\Personal` |
| Personal drive letter | `P:` |

## Jira Service Management

A Jira Service Management space named **NRivasTech Help Desk** was created to document the simulated incidents.

Four incident tickets were created:

| Ticket | Summary | Priority | Final status |
|---|---|---|---|
| `SUP-1` | User unable to sign in after repeated password attempts | Medium | Resolved |
| `SUP-2` | User receives account disabled message when signing in | Medium | Resolved |
| `SUP-3` | User receives Access Denied when opening Personal shared folder | Medium | Resolved |
| `SUP-4` | Personal network drive missing after domain sign-in | Low | Resolved |

Each ticket included an initial description, internal troubleshooting notes, corrective actions, verification results, and a final resolution summary.

---

## SUP-1: Domain Account Locked

### User-Reported Issue

The user reported being unable to sign into the Windows 11 domain workstation after several unsuccessful password attempts.

Other domain users were able to sign in normally, and the workstation could communicate with the domain controller.

### Incident Simulation

To reproduce the problem, I entered an incorrect password three times on the Windows 11 sign-in screen.

The third unsuccessful attempt triggered the domain account-lockout policy.

Windows displayed a message stating that the referenced account was currently locked out and could not be logged on to.

![SUP-1 account lockout scenario](../screenshots/08-helpdesk-scenarios/01-sup1-scenario.png)

### Investigation

I opened Active Directory Users and Computers on `CA-DC-01`, located Laura’s account, and reviewed the account properties.

The account showed that it had been locked after reaching the configured invalid-password threshold.

### Root Cause

The user account reached the domain’s account-lockout threshold after three incorrect password attempts.

Active Directory automatically locked the account to prevent additional authentication attempts.

### Resolution

I performed the following corrective actions:

1. Opened Laura’s account properties in Active Directory Users and Computers.
2. Cleared the account lockout.
3. Selected **User must change password at next logon**.
4. Had the user sign into the Windows 11 workstation.
5. Allowed the user to create a new password during the next sign-in.

![Laura account unlocked](../screenshots/08-helpdesk-scenarios/02-sup1-unlock-account.png)

![Password change required at next logon](../screenshots/08-helpdesk-scenarios/03-sup1-reset-password.png)

### Verification

The user successfully changed the password and signed into the Windows 11 domain workstation.

I then ran:

```cmd
whoami
echo %logonserver%
```

The output confirmed the signed-in domain identity and showed that authentication was handled by the NRivasTech domain controller.

![Successful domain login after account unlock](../screenshots/08-helpdesk-scenarios/04-sup1-successful-domain-login.png)

### Jira Resolution

The investigation, root cause, corrective actions, and verification results were added to the Jira incident as an internal note.

The ticket was then moved to **Resolved**.

![Resolved SUP-1 Jira ticket](../screenshots/08-helpdesk-scenarios/15-jira-sup1-ticket-resolved.png)

### Skills Demonstrated

- Active Directory account-lockout troubleshooting
- Password-policy testing
- Account unlocking
- Password-change workflow
- Domain authentication verification
- Jira incident documentation

---

## SUP-2: Disabled Domain Account

### User-Reported Issue

The user reported receiving a message that the account had been disabled and could not be used to sign into the Windows 11 domain workstation.

### Incident Simulation

On `CA-DC-01`, I opened Active Directory Users and Computers, right-clicked Laura’s account, and selected **Disable Account**.

I then attempted to sign into the Windows 11 VM using Laura’s credentials.

Windows displayed a message stating that the account had been disabled.

![SUP-2 disabled-account scenario](../screenshots/08-helpdesk-scenarios/05-sup2-account-disabled-scenario.png)

### Investigation

I returned to Active Directory Users and Computers and confirmed that Laura’s user object displayed the disabled-account icon.

The issue affected only Laura’s account, while the Windows 11 client remained connected to the domain.

### Root Cause

Laura’s Active Directory account had been administratively disabled.

A disabled domain account cannot authenticate even when the correct password is entered.

### Resolution

I right-clicked Laura’s account in Active Directory Users and Computers and selected **Enable Account**.

![Laura account enabled](../screenshots/08-helpdesk-scenarios/06-sup2-enable-account.png)

### Verification

I attempted the Windows 11 sign-in again using valid credentials.

Laura successfully authenticated to the domain workstation.

I then ran:

```cmd
whoami
echo %logonserver%
```

The output confirmed Laura’s domain identity and the authenticating domain controller.

![Successful login after enabling account](../screenshots/08-helpdesk-scenarios/07-sup2-successful-domain-login.png)

### Jira Resolution

The investigation and corrective action were documented in Jira Service Management.

The incident was marked **Resolved** after successful authentication was verified from the Windows 11 workstation.

![Resolved SUP-2 Jira ticket](../screenshots/08-helpdesk-scenarios/16-jira-sup2-ticket-resolved.png)

### Skills Demonstrated

- Active Directory account-status investigation
- Disabling and enabling domain users
- Windows authentication troubleshooting
- Command-line identity verification
- Jira resolution documentation

---

## SUP-3: Access Denied to Personal Shared Folder

### User-Reported Issue

The user reported receiving an Access Denied message when attempting to open the Personal shared folder.

The user could sign into the domain workstation and communicate with the server, but could not access the protected network resource.

### Incident Simulation

On `CA-DC-01`, I located the Personal shared folder and opened:

```text
Properties
→ Sharing
→ Advanced Sharing
→ Permissions
```

I removed Laura from the folder’s share-level permissions.

I then attempted to access the folder from the Windows 11 workstation while signed in as Laura.

Windows displayed an Access Denied message.

![SUP-3 shared-folder access-denied scenario](../screenshots/08-helpdesk-scenarios/08-sup3-shared-drive-access-denied-scenario.png)

### Investigation

I confirmed the following:

1. Laura could authenticate to the domain.
2. The Windows 11 client could communicate with `CA-DC-01`.
3. The UNC path was correct.
4. The Personal share remained available.
5. Laura was missing from the share-level permission list.

Because the network path and server connectivity were working, the issue was isolated to the shared-folder permissions.

![Laura missing from the share permissions](../screenshots/08-helpdesk-scenarios/09-sup3-user-not-permitted.png)

### Root Cause

Laura had been removed from the Personal folder’s share-level permissions.

The user therefore lacked permission to access the shared resource over the network.

### Resolution

I returned to:

```text
Properties
→ Sharing
→ Advanced Sharing
→ Permissions
```

I added Laura back to the permission list and granted:

- Change
- Read

The user was not granted Full Control.

![Laura restored to the share permissions](../screenshots/08-helpdesk-scenarios/10-sup3-user-added-to-permissions.png)

Direct user permissions were used for this controlled troubleshooting scenario.

In a production environment, access would normally be assigned through an Active Directory security group to simplify administration and auditing.

### Verification

Laura attempted to access the Personal shared folder again from the Windows 11 domain workstation.

The folder opened successfully.

The user was also able to access files within the share, confirming that the restored permissions were functioning.

![Successful access to the Personal share](../screenshots/08-helpdesk-scenarios/11-sup3-successful-access-to-personal-drive.png)

### Jira Resolution

The missing share-level permissions were documented as the root cause.

The corrective actions and successful access test were entered into Jira, and the ticket was moved to **Resolved**.

![Resolved SUP-3 Jira ticket](../screenshots/08-helpdesk-scenarios/17-jira-sup3-ticket-resolved.png)

### Skills Demonstrated

- UNC path testing
- Shared-folder troubleshooting
- Share-level permission administration
- Read and Change permission assignment
- Least-privilege access control
- Client-side access verification
- Jira incident resolution

---

## SUP-4: Personal Network Drive Missing

### User-Reported Issue

The user reported that the personal `P:` network drive was missing after signing into the Windows 11 domain workstation.

The user could authenticate successfully, but the expected personal drive did not appear in File Explorer.

### Incident Simulation

On `CA-DC-01`, I opened Laura’s Active Directory properties and selected the **Profile** tab.

Under **Home folder**, I removed the configured `P:` drive assignment and UNC path.

Laura then signed out and signed back in.

The `P:` drive no longer appeared in File Explorer.

![SUP-4 missing mapped-drive scenario](../screenshots/08-helpdesk-scenarios/12-sup4-mapped-drive-missing-scenario.png)

### Investigation

I reviewed the following:

1. Laura could authenticate to the domain.
2. The Windows 11 client could communicate with the file server.
3. The Personal shared folder still existed.
4. Laura retained permission to access the folder.
5. The `P:` drive was absent from File Explorer.
6. Laura’s Active Directory Profile tab no longer contained a home-drive mapping.

Because direct folder access remained available but the drive letter was missing, the issue was identified as a mapping configuration problem rather than a file-permission problem.

### Root Cause

Laura’s Active Directory home-folder configuration was missing.

Without a configured drive letter and UNC path, Windows did not automatically map the Personal share during domain sign-in.

### Resolution

I opened Laura’s Active Directory properties and restored the home-folder configuration.

| Setting | Configuration |
|---|---|
| Drive letter | `P:` |
| Home-folder path | `\\CA-DC-01\Personal` |

Laura then signed out and signed back in so that the updated profile settings could be applied.

![Personal drive mapping restored](../screenshots/08-helpdesk-scenarios/13-sup4-mapped-drive-configured.png)

### Verification

The `P:` drive reappeared in File Explorer and opened successfully.

![Successful access to the restored P drive](../screenshots/08-helpdesk-scenarios/14-sup4-access-to-drive-confirmation.png)

### Jira Resolution

The missing Active Directory home-folder configuration was documented as the root cause.

The corrected drive assignment, UNC path, and successful verification were entered into Jira Service Management.

The incident was then moved to **Resolved**.

![Resolved SUP-4 Jira ticket](../screenshots/08-helpdesk-scenarios/18-jira-sup4-ticket-resolved.png)

### Skills Demonstrated

- Active Directory Profile administration
- Home-folder mapping
- Mapped-drive troubleshooting
- UNC path verification
- Sign-out and sign-in testing
- Jira incident resolution

---

## Troubleshooting Methodology

Across all four incidents, I followed a consistent troubleshooting process:

1. Reviewed the user-reported symptoms.
2. Confirmed the affected account, workstation, and resource.
3. Reproduced the problem in the controlled lab.
4. Determined whether the issue involved authentication, account status, permissions, or drive mapping.
5. Located the relevant setting on `CA-DC-01`.
6. Confirmed the root cause before making changes.
7. Applied the least disruptive corrective action.
8. Retested the issue from the Windows 11 user session.
9. Used commands such as `whoami` and `echo %logonserver%` when appropriate.
10. Documented the investigation and resolution in Jira Service Management.
11. Moved the ticket to Resolved only after successful client-side verification.

## Key Lessons

### Verify the Resolution from the User’s Workstation

Server-side configuration alone does not prove that an incident is resolved.

Each scenario was tested again from the Windows 11 domain client after the corrective action was completed.

### Separate Authentication Issues from Permission Issues

The account-lockout and disabled-account tickets prevented domain authentication.

The shared-folder ticket allowed authentication but denied access to a specific network resource.

The missing-drive ticket allowed authentication and folder access, but the automatic drive mapping was missing.

Distinguishing between these symptoms helped identify the correct troubleshooting area.

### Document the Root Cause

Each Jira ticket records:

- Why the incident occurred
- What setting was changed
- How the resolution was verified

This provides a clearer technical record than documenting only the final fix.

### Apply Least Privilege

For the Personal share, Laura received only the Read and Change permissions required for normal file access rather than Full Control.

## Skills Demonstrated

The completed scenarios demonstrate experience with:

- Active Directory account administration
- Account-lockout recovery
- Disabled-account recovery
- Password-change workflows
- Windows domain authentication
- Shared-folder permissions
- Personal network-drive configuration
- Client-side troubleshooting
- Jira Service Management
- Incident documentation
- Root-cause analysis
- Resolution verification

## Result

The four simulated incidents demonstrated practical Tier 1 help desk skills involving Active Directory accounts, authentication, shared-folder permissions, and mapped network drives.

Each incident was reproduced, investigated, resolved, verified, and documented within Jira Service Management.

The completed tickets provide evidence that the NRivasTech environment can be used not only to configure Windows infrastructure, but also to simulate and document realistic end-user support incidents.

The next section documents endpoint management, inventory reporting, Active Directory agent deployment, and patch-management activity through Action1.
