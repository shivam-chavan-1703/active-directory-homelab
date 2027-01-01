# Windows 10 Pro — Domain Workstation Implementation

[Back to project overview](README.md) · [Windows Server implementation](windows-server.md)

## 1. Deployment overview

CLIENT01 is a Windows 10 Pro virtual workstation used to validate centralized identity, DNS, domain membership and security group behavior in `shivamlab.local`. The client has been installed, joined to the domain, moved into the Workstations OU and used for a successful employee sign-in.

## 2. Virtual machine provisioning

A Windows 10 Pro VM was created and installed in VMware Workstation Pro. Its network was configured to communicate with the existing DC01 infrastructure through VMnet8 (NAT), avoiding changes to the domain controller's network. Actual vCPU, RAM and disk capacity should be recorded from VMware settings; these values are not present in the setup notes.

<!-- ![Client VM settings](images/client-vm-settings.png) -->
<!-- ![Windows 10 Pro installation](images/client-installation.png) -->

## 3. Static network configuration

The client uses manual IPv4 addressing because VMware DHCP is disabled on VMnet8. Its preferred DNS server is DC01, enabling AD service discovery.

| Parameter | Applied value |
| --- | --- |
| Virtual network | VMnet8 (NAT) |
| IPv4 | `10.0.2.20` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `10.0.2.2` |
| Preferred DNS | `10.0.2.10` |
| Alternate DNS | Blank |

Configuration procedure:

1. Open VMware VM settings → Network Adapter and select NAT (VMnet8).
2. Inside the guest, run `ncpa.cpl` and open Ethernet adapter Properties.
3. Open Internet Protocol Version 4 (TCP/IPv4) Properties and enter the values above.
4. Save the configuration and start both VMs.

<!-- ![Client IPv4 configuration](images/client-ipv4.png) -->

## 4. Connectivity and DNS validation

The following commands were used to verify addressing, network reachability and domain controller discovery:

```cmd
ipconfig /all
ping 10.0.2.10
ping 10.0.2.2
nslookup shivamlab.local
nslookup -type=SRV _ldap._tcp.dc._msdcs.shivamlab.local
```

| Test | Recorded result |
| --- | --- |
| Client addressing | `10.0.2.20/24`, gateway `10.0.2.2`, DNS `10.0.2.10` |
| DC01 connectivity | 0% packet loss |
| NAT gateway connectivity | 0% packet loss |
| Domain DNS lookup | Resolved to `10.0.2.10` |
| LDAP SRV lookup | Returned `dc01.shivamlab.local`, advertised port 389 |

### Troubleshooting: SRV lookup

The initial query failed due to command syntax errors (missing space after SRV and `ds` instead of `dc`). Exiting interactive nslookup and executing the corrected command resolved the issue. The DNS server label `UnKnown` was observed; a missing reverse/PTR record is a possible explanation, not a confirmed diagnosis. Forward and SRV resolution succeeded. An advertised LDAP port in DNS does not independently prove TCP connectivity to that port.

<!-- ![Connectivity tests](images/client-connectivity.png) -->
<!-- ![DNS and SRV resolution](images/client-dns-srv.png) -->

## 5. Computer naming and domain join

The client was renamed to `CLIENT01` before joining the domain.

1. Run `sysdm.cpl` → Computer Name → Change.
2. Set the computer name to CLIENT01 and restart.
3. Reopen Computer Name → Change and select Domain.
4. Enter `shivamlab.local` and authenticate using authorized domain credentials.
5. Accept the domain welcome message and restart.

The domain join was reported successful. DC01 subsequently returned an enabled CLIENT01 computer object with FQDN `CLIENT01.shivamlab.local`. The account was moved from the default Computers container to the Workstations OU. See [server-side registration](windows-server.md#5-domain-computer-registration).

<!-- ![Client computer name](images/client-hostname.png) -->
<!-- ![Domain join confirmation](images/client-domain-join.png) -->

## 6. Secure channel verification

The following PowerShell command was run on CLIENT01:

```powershell
Test-ComputerSecureChannel -Verbose
```

The test was reported successful. The expected Boolean result is `True`; the raw output is not included in the supplied notes. This checks the workstation's secure channel to the domain, distinct from basic network reachability.

<!-- ![Secure channel verification](images/client-secure-channel.png) -->

## 7. Domain authentication validation

A standard employee account, `akshay.chavan`, was used to sign in to CLIENT01. This verified the domain identity workflow beyond the computer join itself.

Commands executed in the employee session:

```cmd
whoami
echo %LOGONSERVER%
echo %USERDNSDOMAIN%
whoami /groups
klist
```

| Validation | Observed result |
| --- | --- |
| User identity | `shivamlab\akshay.chavan` |
| Logon server | `\\DC01` |
| DNS domain | `SHIVAMLAB.LOCAL` |
| Departmental group | `SHIVAMLAB\IT-Users` |
| Kerberos cache | 5 cached tickets |
| Kerberos encryption | AES-256 reported |
| Session integrity | Medium |

The results demonstrate domain sign-in, a DC01 logon server, the IT-Users group in the user's access token and Kerberos ticket acquisition. Domain Users was not explicitly visible in the recorded group output. Medium integrity describes the current session and does not alone prove the absence of every administrative membership.

<!-- ![Employee domain sign-in](images/client-domain-login.png) -->
<!-- ![Domain identity and group token](images/client-whoami.png) -->
<!-- ![Kerberos tickets](images/client-kerberos.png) -->

## 8. Implementation boundary

CLIENT01 is ready for user and computer Group Policy testing. No policy enforcement results have been recorded yet. Future client-side validation will include policy refresh and resultant policy reporting (`gpupdate /force`, `gpresult /r`), employee access to shared resources, password reset and account lockout scenarios. These are planned exercises rather than completed configurations.
