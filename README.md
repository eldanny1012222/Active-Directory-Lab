# Active Directory Lab

## Overview

This project documents the deployment and configuration of a small Windows enterprise environment using Windows Server and Windows 11 virtual machines.

The lab was built to practice core Windows infrastructure and cybersecurity concepts, including Active Directory Domain Services, DNS, domain authentication, computer domain joining, and Group Policy management.

## Lab Objectives

* Deploy a Windows Server Domain Controller
* Configure Active Directory Domain Services
* Configure DNS for an Active Directory domain
* Create and manage the `daniel.local` domain
* Join a Windows 11 workstation to the domain
* Verify domain authentication
* Create and apply a Group Policy Object
* Validate communication between the workstation and Domain Controller

## Lab Environment

| System   | Role                           | Operating System |
| -------- | ------------------------------ | ---------------- |
| DC01     | Domain Controller / DNS Server | Windows Server   |
| CLIENT01 | Domain Workstation             | Windows 11       |

### Domain

`daniel.local`

### Network

`192.168.10.0/24`

## Network Topology

```text
                 +----------------------+
                 |        DC01          |
                 |  Domain Controller   |
                 |  Active Directory    |
                 |        DNS           |
                 | 192.168.10.10        |
                 +----------+-----------+
                            |
                       AD-LAB Network
                            |
                 +----------+-----------+
                 |      CLIENT01        |
                 |      Windows 11      |
                 | 192.168.10.20        |
                 +----------------------+
```

## Active Directory Configuration

Active Directory Domain Services was installed and configured on `DC01`.

The domain `daniel.local` was created and verified using Active Directory Users and Computers.

`CLIENT01` was successfully added to the domain and appeared under the **Computers** container.

## DNS Configuration

DNS was configured on `DC01` to support the Active Directory environment.

DNS resolution was tested from `CLIENT01` using:

```powershell
nslookup daniel.local
```

The client successfully communicated with the Domain Controller's DNS service.

## Domain Join

`CLIENT01` was successfully joined to the `daniel.local` domain.

The computer account was verified in Active Directory Users and Computers.

## Domain Authentication

Domain authentication was tested by logging into `CLIENT01` using:

```text
DANIEL\Administrator
```

The domain identity was verified with:

```powershell
whoami
```

Expected result:

```text
daniel\administrator
```

## Group Policy

A Group Policy Object named:

```text
Lab - Security Policy
```

was created and linked to the `daniel.local` domain.

A minimum password length policy of 12 characters was configured.

The policy was verified on `CLIENT01` using:

```powershell
gpresult /r
```

The GPO appeared under **Applied Group Policy Objects**.

## Verification

The following tests were completed successfully:

* Active Directory Domain Services (`NTDS`) service running
* DNS service running
* `daniel.local` domain verified
* `CLIENT01` computer account present in Active Directory
* Successful ping from `CLIENT01` to `DC01`
* Successful DNS lookup for `daniel.local`
* Successful domain authentication
* Group Policy successfully applied to `CLIENT01`

## Skills Demonstrated

* Active Directory Domain Services
* Windows Server Administration
* DNS
* Domain Controllers
* Active Directory Users and Computers
* Group Policy Management
* Windows Domain Authentication
* PowerShell
* Network Troubleshooting
* Virtual Machine Administration

## Screenshots

### DC01 Server Configuration

![DC01 Server Configuration](01-dc01-local-server.png)

### Active Directory Domain

![Active Directory Domain](02-active-directory-domain.png)

### CLIENT01 in Active Directory

![CLIENT01 in Active Directory](03-client01-in-active-directory.png)

### DNS Configuration

![DNS Configuration](04-dns-daniel-local.png)

### CLIENT01 IP Configuration

![CLIENT01 IP Configuration](05-client01-ip-configuration.png)

### CLIENT01 Ping to DC01

![Ping Test](06-client01-ping-dc01.png)

### DNS Resolution

![DNS Resolution](07-dns-resolution.png)

### Domain Authentication

![Domain Authentication](08-domain-login.png)

### Group Policy Applied

![Group Policy Applied](09-group-policy-applied.png)

### DC01 Services

![DC01 Services](10-dc01-services-running.png)

## Conclusion

This lab provided hands-on experience deploying and managing a Windows enterprise infrastructure environment.

The completed environment demonstrates the relationship between Active Directory, DNS, domain authentication, and Group Policy in a Windows domain environment.
