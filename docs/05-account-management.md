# Active Directory Account Management

## Overview

This section documents common Active Directory account-administration and troubleshooting tasks performed in the Windows Server 2022 help desk environment.

The tasks simulate requests and incidents that an entry-level IT support technician may encounter, including user-account management, password resets, disabled accounts, expired accounts, logon restrictions, and account lockouts.

## Objectives

- Create and maintain Active Directory user accounts
- Review and update user properties
- Reset user passwords
- Enable and disable accounts
- Configure account expiration
- Configure permitted logon hours
- Reproduce common Windows sign-in errors
- Identify and unlock a locked domain account
- Verify that account access is restored

## Lab Accounts

The domain accounts used for testing were stored in the `Lab Users` organizational unit within Active Directory Users and Computers.

Fictional or lab-only account information was used so that the environment did not expose real employee data.

![Lab user accounts](../screenshots/05-account-management/01-lab-user-accounts.png)

## User Properties

Active Directory user objects contain information that can help identify an employee and organize the account within the company.

Available fields include:

- Display name
- Description
- Job title
- Department
- Company
- Manager
- Contact information

I reviewed the properties of the Laura Valdez and Bob test accounts.

![Active Directory user properties](../screenshots/05-account-management/02-user-account-properties.png)

## Disabling and Enabling Accounts

A domain account can be disabled when access must be temporarily suspended or when a user leaves an organization.

I disabled the Bob test account and confirmed that Active Directory displayed the disabled-account icon.

![Disabled Active Directory account](../screenshots/05-account-management/03-disabled-user-bob-account.png)

I then attempted to sign into the Windows 11 client with the disabled account.

Windows prevented authentication and displayed a message stating that the account had been disabled.

![Disabled account sign-in error](../screenshots/05-account-management/04-disabled-account-signin-error.png)

After testing, I re-enabled the account and verified that normal authentication was restored.

## Logon-Hour Restrictions

Active Directory can restrict the days and hours during which a user is permitted to authenticate.

I temporarily restricted the test account during the current time period through the user’s account properties.

![User logon-hour configuration](../screenshots/05-account-management/05-user-logon-hours.png)

When the user attempted to sign in during the restricted period, Windows denied authentication and displayed a time-restriction message.

![Logon-hours sign-in error](../screenshots/05-account-management/06-logon-hours-signin-error.png)

After verification, I restored the user’s permitted logon schedule.

## Account Expiration

Account-expiration settings can be used for temporary employees, contractors, interns, or other accounts that should stop functioning after a defined date.

I temporarily configured the test account with an expired date.

![Account expiration configuration](../screenshots/05-account-management/07-account-expiration-setting.png)

When the user attempted to sign in, Windows denied authentication and displayed an account-expiration message.

![Expired account sign-in error](../screenshots/05-account-management/08-expired-account-signin-error.png)

After testing, the expiration setting was returned to its original configuration.

## Password Reset

Active Directory Users and Computers allows authorized support personnel to reset a domain user’s password.

During the reset process, a support technician may also select **User must change password at next logon** so that the user creates a private password after receiving temporary credentials.

No passwords or temporary credentials are displayed in this repository.

## Account Lockout Scenario

To simulate a common help desk incident, I entered an incorrect password repeatedly until the account reached the domain’s configured lockout threshold.

The user was then unable to authenticate to the Windows 11 client.

On the domain controller, I opened the user’s Active Directory properties and confirmed that the account was locked.

![Locked Active Directory account](../screenshots/05-account-management/09-locked-account.png)

I cleared the account lockout and verified that the user could successfully authenticate again.

![Successful login after account unlock](../screenshots/05-account-management/10-account-unlocked-verification.png)

## Troubleshooting Process

For each account-related issue, I followed a consistent troubleshooting process:

1. Confirmed the affected username and sign-in error.
2. Located the user in Active Directory Users and Computers.
3. Reviewed whether the account was disabled, expired, restricted, or locked.
4. Applied the appropriate corrective action.
5. Retested authentication from the Windows 11 domain client.
6. Verified that the user could sign in successfully.
7. Restored temporary lab settings after completing the test.

## Skills Demonstrated

- Active Directory user administration
- User-property management
- Password resets
- Account enabling and disabling
- Logon-hour configuration
- Account-expiration configuration
- Account-lockout troubleshooting
- Windows sign-in error analysis
- Client-side resolution verification

## Result

The account-management scenarios demonstrated the ability to maintain Active Directory users and diagnose common authentication failures.

Disabled accounts, expired accounts, logon-hour restrictions, and account lockouts were reproduced in the controlled lab, corrected through Active Directory Users and Computers, and verified from the Windows 11 domain workstation.

The next section documents shared folders, share permissions, NTFS permissions, security groups, and mapped network drives.
