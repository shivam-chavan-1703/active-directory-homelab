# Active Directory Home Lab

A virtualized enterprise-style Windows infrastructure built with VMware Workstation Pro, Windows Server 2025 and Windows 10 Pro. The project models a small organization with IT, HR and Finance departments, using centralized identity, network services, role-based access and endpoint management. It provides a practical environment for developing system administration, troubleshooting and hybrid cloud skills.

## Key objectives

- Build and maintain a virtualized Windows server and workstation environment.
- Deploy Active Directory Domain Services (AD DS) and DNS; administer domain identities and computer accounts.
- Design departmental organizational units (OUs), security groups and least-privilege access controls.
- Integrate Windows clients with the domain and validate DNS, secure channels and Kerberos authentication.
- Manage employee onboarding, password resets, account lockouts, offboarding and delegated administration.
- Implement Group Policy for endpoint configuration, security baselines and user restrictions.
- Deploy file services, shared folders, NTFS permissions and group-based resource access.
- Configure DHCP, advanced DNS and remote administration using RSAT.
- Automate administrative tasks using PowerShell and practice monitoring, troubleshooting, backup and recovery.
- Extend the lab toward Azure and hybrid identity as a later learning phase.

## Tools and technologies

| Technology | Role in the project |
| --- | --- |
| VMware Workstation Pro | Virtual machine hosting and NAT networking |
| Windows Server 2025 | Domain controller and infrastructure services |
| Windows 10 Pro | Domain-joined endpoint for administration and testing |
| AD DS, ADUC | Centralized directory and object administration |
| Windows DNS, Kerberos, LDAP | Name resolution, authentication and directory access |
| PowerShell, Command Prompt | Configuration, validation and troubleshooting |
| Group Policy Management | Centralized user and computer policy management |
| DHCP, SMB, NTFS, RSAT | Planned network, file and remote management services |
| Microsoft Azure / Microsoft Entra ID | Planned cloud and hybrid identity extension |
| GitHub, Markdown, Mermaid | Technical documentation and architecture diagrams |

## Lab infrastructure and requirements

| Resource | DC01 | CLIENT01 |
| --- | --- | --- |
| Guest OS | Windows Server 2025 | Windows 10 Pro |
| Role | Domain controller / DNS | Domain workstation |
| Allocated vCPU | To record | To record |
| Allocated RAM | To record | To record |
| Virtual disk capacity | To record | To record |
| Virtual network | VMnet8 (NAT) | VMnet8 (NAT) |
| IPv4 | `10.0.2.10/24` | `10.0.2.20/24` |
| Gateway | `10.0.2.2` | `10.0.2.2` |
| Preferred DNS | Server NIC value to verify | `10.0.2.10` |
| Domain | `shivamlab.local` | `shivamlab.local` |

Host prerequisites: hardware virtualization enabled, VMware Workstation Pro, sufficient CPU/RAM and storage to run both VMs simultaneously, and Windows installation media. Record actual allocations from VMware VM settings rather than substituting recommended specifications.

> Windows 10 Pro is retained for this lab. Standard Windows 10 support ended in October 2025; use an appropriately supported or isolated endpoint for security-sensitive workloads.

## Architecture

```mermaid
flowchart TD
    H[Physical host / VMware Workstation Pro] --> N[VMnet8 NAT - 10.0.2.0/24]
    N --> D[DC01 - Windows Server 2025 - 10.0.2.10]
    N --> C[CLIENT01 - Windows 10 Pro - 10.0.2.20]
    N --> G[NAT gateway - 10.0.2.2]
    D --> A[AD DS and DNS - shivamlab.local]
    C -->|DNS and domain authentication| A
```

Both VMs use the existing NAT network. VMware DHCP is disabled on VMnet8, so guest addresses are configured manually. VMnet1 (`192.168.121.0`, host-only) is available but is not used for this implementation. The client uses DC01 for DNS to discover Active Directory services.

## Implementation roadmap

| Phase | Scope |
| --- | --- |
| 01 – Virtual infrastructure | VM provisioning, guest OS installation, virtual networking and static addressing |
| 02 – Directory services | AD DS deployment, forest/domain creation, DNS configuration and health checks |
| 03 – Endpoint integration | Client provisioning, DNS discovery, domain join and secure channel validation |
| 04 – Identity administration | OU design, users, groups, membership, delegation and account lifecycle |
| 05 – Group Policy | User/computer policies, security filtering, password and lockout policies, troubleshooting |
| 06 – Resource access | SMB shares, NTFS permissions, role-based access and access testing |
| 07 – Network services | DHCP scopes, reservations, DNS reverse zones and troubleshooting |
| 08 – Operations | RSAT, PowerShell automation, event logs, monitoring, backup and recovery |
| 09 – Cloud extension | Azure fundamentals, virtual networking and hybrid identity exploration |

## Repository documentation

| File | Contents |
| --- | --- |
| [windows-server.md](windows-server.md) | Server configuration, directory design, account provisioning and server-side validation |
| [windows-client.md](windows-client.md) | Client deployment, domain integration and authentication evidence |
| [images/](images/) | Configuration screenshots and test evidence |

## Documentation approach

Implementation records distinguish applied settings from planned changes and reported results from unverified tests. Screenshots are stored alongside the documentation using relative paths. Credentials, product keys and sensitive identifiers are excluded from published evidence.
