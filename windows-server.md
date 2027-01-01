# Windows Server 2025 — Domain Controller Implementation

[Back to project overview](README.md) · [Windows client implementation](windows-client.md)

## 1. Deployment overview

DC01 provides centralized directory services and DNS for the `shivamlab.local` forest. The initial server deployment was recorded as completed on 23 December 2026. Subsequent work established the departmental directory structure and provisioned identities for a simulated IT, HR and Finance organization.

## 2. Virtual machine and operating system

A Windows Server 2025 VM was created in VMware Workstation Pro and the operating system installed. The VM was designated as the domain controller, `DC01`. Exact guest edition, installation option, vCPU, RAM and disk allocation are not recorded in the supplied setup notes and should be added from the VM settings.

<!-- ![DC01 virtual hardware](images/server-vm-settings.png) -->
<!-- ![Windows Server installation](images/server-installation.png) -->

## 3. Network configuration

| Parameter | Applied / observed value |
| --- | --- |
| Adapter | Ethernet0 |
| VMware network | VMnet8 (NAT) |
| Subnet | `10.0.2.0/24` |
| IPv4 | `10.0.2.10` |
| Subnet mask | `255.255.255.0` |
| Gateway | `10.0.2.2` |
| VMware DHCP | Disabled |
| Server NIC DNS | Not recorded; verify locally |

The existing NAT network was retained when the client was introduced. Moving the server to VMnet1 would have required changing the established addressing and potentially disrupting domain services. Both VMs therefore share VMnet8, with static addresses. No additional host-only adapter was required.

Configuration reference: `ncpa.cpl` → Ethernet0 → Properties → Internet Protocol Version 4 (TCP/IPv4). Record the server's actual DNS client setting before making changes; a single domain controller should use its own AD-aware DNS service rather than a public resolver on its NIC.

<!-- ![DC01 IPv4 settings](images/server-ipv4.png) -->
<!-- ![VMnet8 configuration](images/vmnet8-settings.png) -->

## 4. Active Directory and DNS deployment

The AD DS role was installed, the server promoted to a domain controller, and a new forest and root domain created as `shivamlab.local`. DNS was installed and configured to support the domain.

| Directory parameter | Value |
| --- | --- |
| Forest root / DNS domain | `shivamlab.local` |
| Domain controller | `DC01` |
| Domain controller FQDN | `dc01.shivamlab.local` |
| NetBIOS domain | `SHIVAMLAB` |
| DNS service address | `10.0.2.10` |

Deployment workflow (standard GUI reference for the completed milestone; exact wizard selections were not retained):

1. Server Manager → Manage → Add Roles and Features; select Active Directory Domain Services and required management tools.
2. After role installation, select **Promote this server to a domain controller**.
3. Select **Add a new forest** and enter `shivamlab.local`.
4. Configure domain controller options and a DSRM password; review prerequisites and complete promotion.
5. Restart the server and inspect ADUC and DNS Manager.

Functional levels, database paths and DSRM credentials are not documented here. DNS is essential to AD because clients use service locator (SRV) records to discover domain controllers and authentication services.

<!-- ![AD DS role](images/ad-ds-role.png) -->
<!-- ![Forest configuration](images/new-forest.png) -->
<!-- ![DNS Manager](images/dns-manager.png) -->

## 5. Domain computer registration

After CLIENT01 joined the domain, the computer account was verified on DC01:

```powershell
Get-ADComputer -Identity CLIENT01
```

| Property | Observed result |
| --- | --- |
| Name | `CLIENT01` |
| DNSHostName | `CLIENT01.shivamlab.local` |
| Enabled | `True` |
| ObjectClass | `computer` |
| SamAccountName | `CLIENT01$` |
| Initial DistinguishedName | `CN=CLIENT01,CN=Computers,DC=shivamlab,DC=local` |

The trailing `$` identifies the computer account naming convention. The initial location was the default Computers container; the account was subsequently moved to Workstations.

<!-- ![Computer account verification](images/ad-computer-verification.png) -->

## 6. Organizational unit design

A departmental hierarchy was created using Active Directory Users and Computers (`dsa.msc`). Four root OUs were created first, followed by child OUs for accounts and groups. CLIENT01 was moved from Computers to Workstations.

```text
shivamlab.local
├── Accounts
│   ├── Administrators
│   ├── Disabled
│   └── People
│       ├── IT
│       ├── HR
│       └── Finance
├── Groups
│   ├── IT
│   ├── HR
│   └── Finance
├── Workstations
│   └── CLIENT01
└── Servers
```

| OU | Design purpose |
| --- | --- |
| Accounts/Administrators | Separate administrative identities |
| Accounts/Disabled | Organize disabled accounts during offboarding |
| Accounts/People | Scope employee policies and departmental delegation |
| Groups | Organize role-based security groups |
| Workstations | Target workstation-specific policies |
| Servers | Reserve for future member servers |

Implementation: right-click the appropriate parent in ADUC → New → Organizational Unit; enter the name and retain accidental-deletion protection as instructed. To relocate CLIENT01, right-click its computer object → Move → Workstations. Default containers were preserved; DC01 remains in the Domain Controllers OU by design. OU placement organizes objects and policy scope; it does not grant administrative privileges.

<!-- ![Completed OU hierarchy](images/ad-ou-structure.png) -->
<!-- ![CLIENT01 in Workstations](images/workstations-ou.png) -->

## 7. User account provisioning

Four accounts were created to simulate employee onboarding and a separate administrative identity. Account names follow the `firstname.lastname` convention.

| Account | OU relative to domain | Intended role |
| --- | --- | --- |
| `akshay.chavan` | Accounts/People/IT | IT employee |
| `pratik.parkhe` | Accounts/People/HR | HR employee |
| `aditya.parkhe` | Accounts/People/Finance | Finance employee |
| `shivam.chavan` | Accounts/Administrators | Separate administrative identity |

Procedure: ADUC → appropriate OU → New → User; enter identity and logon name, set a unique temporary password and configure account options. Akshay's account was verified with change password at next logon enabled, password never expires unchecked and account expiration set to Never. The same employee password settings were prescribed for HR and Finance but their individual properties were not independently recorded. No elevated privileges are established merely by creating the administrative identity.

Example UPN: `akshay.chavan@shivamlab.local`; down-level logon: `SHIVAMLAB\akshay.chavan`.

<!-- ![Departmental user accounts](images/ad-user-accounts.png) -->

## 8. Security groups and membership

Four departmental/role groups were created using the Global scope and Security type specified in the setup guide. Global groups organize accounts from the same domain and can later be used in resource access designs.

| Group | OU | Intended member | Evidence |
| --- | --- | --- | --- |
| IT-Users | Groups/IT | `akshay.chavan` | Confirmed in client access token |
| HR-Users | Groups/HR | `pratik.parkhe` | Membership output not supplied |
| Finance-Users | Groups/Finance | `aditya.parkhe` | Membership output not supplied |
| IT-Admins | Groups/IT | `shivam.chavan` | Membership output not supplied |

Creation: ADUC → departmental Groups OU → New → Group → Global / Security. Membership workflow: group Properties → Members → Add → enter account → Check Names → Apply. The intended assignments above are not all independently verified. IT-Admins is a role group, not an automatic grant of Domain Admin rights.

Validation commands for recording the remaining evidence:

```powershell
Get-ADGroupMember -Identity 'IT-Users'
Get-ADGroupMember -Identity 'HR-Users'
Get-ADGroupMember -Identity 'Finance-Users'
Get-ADGroupMember -Identity 'IT-Admins'
```

<!-- ![Security groups](images/ad-security-groups.png) -->
<!-- ![Group membership results](images/ad-group-membership.png) -->

## 9. Validation and operational evidence

Client-side tests confirmed connectivity to DC01, DNS resolution, LDAP SRV discovery, domain joining and Kerberos authentication. See [client validation](windows-client.md#7-domain-authentication-validation). Secure channel verification was reported successful. Full domain controller diagnostics were not supplied.

Additional server-side checks to record (not claimed as executed):

```powershell
Get-ADDomain
Get-ADForest
Get-ADDomainController
Get-DnsServerZone
Get-ADOrganizationalUnit -Filter *
Get-ADComputer CLIENT01 -Properties DistinguishedName
Get-ADGroup -Filter * -SearchBase 'OU=Groups,DC=shivamlab,DC=local'
dcdiag /test:DNS /v
net share
```

## 10. Implementation boundary

The next activity is Group Policy Management. The intended first policy restricts Control Panel and Settings for departmental users by linking a user policy to Accounts/People, leaving the separate Administrators OU outside that link. No GPO creation, application or testing has been confirmed yet. Further work includes account lifecycle operations, file permissions, DHCP, reverse DNS, remote administration and recovery.
