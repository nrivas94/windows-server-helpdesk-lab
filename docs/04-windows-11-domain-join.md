# Windows 11 Domain Join

## Overview

This section documents the configuration of the Windows 11 client and its integration with the `nrivastech.com` Active Directory domain.

The client was configured with a static IP address, assigned the domain controller as its DNS server, joined to the domain, and tested using a domain user account.

Because this lab was completed before the portfolio documentation was created, the screenshots show the current working configuration rather than every original installation step.

## Objectives

- Verify the Windows 11 edition
- Configure the client computer name
- Configure static IPv4 and DNS settings
- Test communication with the domain controller
- Join the client to the Active Directory domain
- Confirm the client computer object in Active Directory
- Sign in using a domain user account
- Verify the authenticating domain controller

## Windows 11 Client Configuration

| Setting | Configuration |
|---|---|
| Client computer name | `Desktop01` |
| Operating system | Windows 11 Pro |
| Client IP address | `10.1.10.3` |
| Subnet mask | `255.0.0.0` |
| Default gateway | `10.1.10.1` |
| Preferred DNS server | `10.1.10.2` |
| Active Directory domain | `nrivastech.com` |
| Domain controller | `CA-DC-01` |

Windows 11 Pro was used because Windows 11 Home does not support joining a traditional on-premises Active Directory domain.

![Windows 11 client information](../screenshots/04-windows-11-domain-join/01-windows11-client-information.png)

## Network Configuration

The Windows 11 client was assigned a static IPv4 address on the same virtual network as the domain controller.

The preferred DNS server was configured as `10.1.10.2`, which is the IP address of `CA-DC-01`. This allows the client to locate Active Directory services and resolve the `nrivastech.com` domain.

![Windows 11 client network configuration](../screenshots/04-windows-11-domain-join/02-client-network-configuration.png)

## Connectivity Testing

Before joining the domain, I verified that the client could communicate with the domain controller and resolve the Active Directory domain.

Commands used included:

```cmd
ping 10.1.10.2
ping CA-DC-01
nslookup nrivastech.com
```

The client successfully reached the domain controller by both IP address and hostname with no packet loss.

The `nslookup` command returned `10.1.10.2` for `nrivastech.com`, confirming that forward DNS resolution was working. The output also displayed `Server: Unknown` because a reverse DNS record for the DNS server had not been configured.

![Domain controller connectivity and DNS testing](../screenshots/04-windows-11-domain-join/03-domain-controller-connnectivity.png)

## Joining the Active Directory Domain

After confirming network connectivity and DNS resolution, the Windows 11 computer was joined to the `nrivastech.com` domain using authorized domain-administrator credentials.

After Windows confirmed that the computer had successfully joined the domain, the client was restarted.

The Windows system information then showed that `Desktop01` belonged to the `nrivastech.com` domain.

![Windows 11 client joined to the domain](../screenshots/04-windows-11-domain-join/04-client-joined-to-domain.png)

## Active Directory Computer Object

After the domain join completed, the `Desktop01` computer object appeared in Active Directory Users and Computers on `CA-DC-01`.

This confirmed that the domain controller recognized the Windows 11 system as a managed domain computer.

![Windows 11 computer object in Active Directory](../screenshots/04-windows-11-domain-join/05-client-computer-object.png)

## Domain User Authentication

I signed into the Windows 11 client using an Active Directory domain user account.

The following commands were used to verify the authenticated user and logon server:

```cmd
whoami
echo %logonserver%
```

The results confirmed that the user was signed in through the `nrivastech.com` domain and that `CA-DC-01` handled the authentication request.

![Domain user login verification](../screenshots/04-windows-11-domain-join/06-domain-user-login-verification.png)

## Troubleshooting

During DNS testing, `nslookup` displayed an initial timeout and identified the DNS server as `Unknown`.

However, the command still successfully resolved `nrivastech.com` to `10.1.10.2`. This confirmed that forward DNS resolution was functioning correctly.

The `Server: Unknown` message indicated that a reverse lookup zone or PTR record had not been configured for the DNS server. Reverse DNS was not required for the Windows 11 client to join or authenticate to the domain.

## Verification

The Windows 11 domain integration was verified by confirming that:

- The client used the correct static IPv4 address
- The preferred DNS server pointed to `CA-DC-01`
- The client could ping the domain controller by IP address
- The client could resolve and ping the domain controller by hostname
- The `nrivastech.com` domain resolved to `10.1.10.2`
- Windows showed that the client belonged to the domain
- The `Desktop01` computer object appeared in Active Directory
- A domain user could successfully sign in
- `whoami` returned the domain user identity
- `%logonserver%` identified `CA-DC-01`

## Result

The Windows 11 Pro client successfully joined the `nrivastech.com` Active Directory domain.

The client can communicate with `CA-DC-01`, resolve internal domain resources through DNS, authenticate domain users, and appear as a managed computer object in Active Directory.

The next section documents common Active Directory account-management and authentication-troubleshooting tasks.
