# Active Directory Lab Setup Guide

This guide documents the deployment of the Active Directory environment in Oracle VirtualBox. It records the configuration that has already been completed and identifies the remaining client setup milestone.

## 1. Lab architecture and prerequisites

The lab uses a Windows Server 2022 virtual machine as the first domain controller for a new forest.

| Component | Value |
|---|---|
| Hypervisor | Oracle VirtualBox 7.2 |
| Server OS | Windows Server 2022 Standard Evaluation |
| Installation type | Desktop Experience |
| VM memory | 4 GB |
| Virtual disk | 50 GB |
| Server hostname | `AD-DC01` |
| Domain | `adlab.test` |
| NetBIOS name | `ADLAB` |

The server is connected to the lab network and uses the pfSense LAN gateway at `192.168.1.1`. The exact VirtualBox adapter mode should match the network design used by the rest of the lab.

## 2. Create the Windows Server virtual machine

1. Open VirtualBox and create a new virtual machine.
2. Select the Windows Server 2022 ISO.
3. Assign 4 GB of memory and create a 50 GB virtual disk.
4. Connect the VM to the intended lab network.
5. Start the VM and follow the Windows installation wizard.
6. Select **Windows Server 2022 Standard Evaluation (Desktop Experience)**.
7. Complete installation, set the local Administrator password, and sign in.

<!-- Screenshot: VirtualBox VM summary showing the OS, memory, and disk allocation. -->
<!-- Screenshot placeholder: ../images/setup/server-vm-configuration.png — VirtualBox Windows Server VM configuration. -->

<!-- Screenshot: Windows Server edition selection showing Desktop Experience. -->
<!-- Screenshot placeholder: ../images/setup/server-edition-selection.png — Windows Server installation edition. -->

<!-- Screenshot: First Windows Server desktop after sign-in. -->
<!-- Screenshot placeholder: ../images/setup/server-first-login.png — Windows Server initial desktop. -->

## 3. Configure the server name

The server was renamed to `AD-DC01`.

1. Open **Server Manager**.
2. Select **Local Server**.
3. Click the current computer name.
4. Select **Change** and enter `AD-DC01`.
5. Apply the change and restart when prompted.
6. Sign in again and confirm the new hostname.

<!-- Screenshot: Server Manager > Local Server showing AD-DC01. -->
<!-- Screenshot placeholder: ../images/setup/server-hostname.png — Server hostname. -->

## 4. Configure a static IPv4 address

A domain controller should use a stable IP address so clients can consistently locate its DNS and directory services.

| Setting | Value |
|---|---|
| IPv4 address | `192.168.1.10` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.1.1` |
| Preferred DNS server | `192.168.1.10` |

1. Open the Network Connections window by running `ncpa.cpl`.
2. Right-click the active Ethernet adapter and select **Properties**.
3. Open **Internet Protocol Version 4 (TCP/IPv4)**.
4. Select **Use the following IP address**.
5. Enter the IP address, subnet mask, and gateway from the table.
6. Set the preferred DNS server to `192.168.1.10`.
7. Apply the settings.
8. Run `ipconfig /all` to confirm the configuration.
9. Test connectivity to the gateway with `ping 192.168.1.1`.

<!-- Screenshot: IPv4 properties with the static address, gateway, and DNS. -->
<!-- Screenshot placeholder: ../images/setup/static-ip-configuration.png — Static IPv4 configuration. -->

<!-- Screenshot: ipconfig /all output confirming the server network settings. -->
<!-- Screenshot placeholder: ../images/setup/server-ip-verification.png — Server IP verification. -->

<!-- Screenshot: Successful ping to the pfSense gateway. -->
<!-- Screenshot placeholder: ../images/setup/gateway-ping.png — Gateway connectivity test. -->

## 5. Install Active Directory Domain Services

1. Open **Server Manager**.
2. Select **Manage > Add Roles and Features**.
3. Choose **Role-based or feature-based installation**.
4. Select the local server, `AD-DC01`.
5. Select **Active Directory Domain Services**.
6. Accept the required features when prompted.
7. Continue through the wizard and select **Install**.
8. Wait for the role installation to complete.

Installing the AD DS role does not automatically make the server a domain controller. The server must be promoted in the next section.

<!-- Screenshot: Add Roles and Features wizard with AD DS selected. -->
<!-- Screenshot placeholder: ../images/setup/add-ad-ds-role.png — AD DS role selection. -->

<!-- Screenshot: AD DS role installation completed. -->
<!-- Screenshot placeholder: ../images/setup/ad-ds-installation-complete.png — AD DS role installation complete. -->

## 6. Promote the server and create a new forest

1. In Server Manager, select the notification flag.
2. Choose **Promote this server to a domain controller**.
3. Select **Add a new forest**.
4. Enter `adlab.test` as the root domain name.
5. On Domain Controller Options, leave **DNS Server** and **Global Catalog** enabled. Leave **Read Only Domain Controller (RODC)** disabled.
6. Set and securely retain the Directory Services Restore Mode (DSRM) password.
7. Review the DNS, NetBIOS, database, log, and SYSVOL pages. This lab retained the default NTDS database, log, and SYSVOL paths.
8. Confirm the NetBIOS domain name is `ADLAB`.
9. Review the prerequisite check and begin installation.
10. Allow the server to restart after promotion.

<!-- Screenshot: Deployment Configuration page with Add a new forest and adlab.test. -->
<!-- Screenshot placeholder: ../images/setup/new-forest-configuration.png — New forest configuration. -->

<!-- Screenshot: Domain Controller Options showing DNS and Global Catalog enabled and RODC disabled. -->
<!-- Screenshot placeholder: ../images/setup/domain-controller-options.png — Domain controller options. -->

<!-- Screenshot: Additional Options page showing ADLAB as the NetBIOS domain name. -->
<!-- Screenshot placeholder: ../images/setup/netbios-domain-name.png — NetBIOS domain name. -->

<!-- Screenshot: Prerequisite Check results. -->
<!-- Screenshot placeholder: ../images/setup/promotion-prerequisite-check.png — Promotion prerequisite check. -->

<!-- Screenshot: Promotion completion or restart prompt. -->
<!-- Screenshot placeholder: ../images/setup/promotion-complete.png — Domain controller promotion complete. -->

### Promotion warnings observed

The prerequisite checks displayed a warning about weaker NT4 secure-channel algorithms and a warning that DNS delegation could not be created because no authoritative parent zone was available. This is a standalone private lab forest with no parent DNS zone, so the DNS delegation warning was expected. Promotion proceeded.

## 7. Validate DNS

The domain controller also provides DNS for the lab domain.

| Item | Value |
|---|---|
| DNS domain | `adlab.test` |
| DNS server | `AD-DC01` |
| DNS server IP | `192.168.1.10` |

Domain-joined clients should use the domain controller for DNS so they can resolve Active Directory records, including service-location (SRV) records.

Run the following commands in PowerShell on `AD-DC01`:

```powershell
Resolve-DnsName AD-DC01.adlab.test
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.adlab.test
```

The host lookup returned `192.168.1.10`, and the LDAP SRV lookup returned a service record identifying the domain controller.

An `nslookup adlab.test 192.168.1.10` query also returned the domain answer after an initial timeout/unknown-server preamble. The lookup itself succeeded; no further troubleshooting was performed during this phase.

<!-- Screenshot: DNS Manager showing the adlab.test forward lookup zone. -->
<!-- Screenshot placeholder: ../images/setup/dns-forward-zone.png — DNS forward lookup zone. -->

<!-- Screenshot: Resolve-DnsName host record result. -->
<!-- Screenshot placeholder: ../images/setup/dns-host-record-check.png — DNS host record verification. -->

<!-- Screenshot: LDAP SRV record lookup result. -->
<!-- Screenshot placeholder: ../images/setup/dns-srv-record-check.png — Active Directory SRV record verification. -->

## 8. Verify the domain controller

The following checks were completed after promotion.

### Identity and domain information

| Command | Observed result |
|---|---|
| `whoami` | `adlab\\Administrator` |
| `echo %USERDOMAIN%` | `ADLAB` |
| `echo %LOGONSERVER%` | `\\\\AD-DC01` |
| `Get-ADDomain` | DNS root `adlab.test`; NetBIOS `ADLAB`; Infrastructure Master `AD-DC01.adlab.test` |
| `Get-ADForest` | Root domain `adlab.test` |
| `net share` | `SYSVOL` and `NETLOGON` shares present |
| `nltest /dsgetdc:adlab.test` | Domain controller discovery succeeded |

<!-- Screenshot: whoami, USERDOMAIN, and LOGONSERVER output. -->
<!-- Screenshot placeholder: ../images/setup/domain-identity-check.png — Domain identity verification. -->

<!-- Screenshot: Get-ADDomain and Get-ADForest output. -->
<!-- Screenshot placeholder: ../images/setup/domain-forest-check.png — Domain and forest information. -->

<!-- Screenshot: net share output showing SYSVOL and NETLOGON. -->
<!-- Screenshot placeholder: ../images/setup/domain-shares-check.png — SYSVOL and NETLOGON shares. -->

<!-- Screenshot: Successful nltest domain controller discovery. -->
<!-- Screenshot placeholder: ../images/setup/domain-controller-discovery.png — Domain controller discovery. -->

### Service health

The following services were checked and reported as **Running**:

- Active Directory Domain Services (NTDS)
- DNS Server
- Netlogon
- Kerberos Key Distribution Center (KDC)
- DFS Replication (DFSR)

### Diagnostic checks

- `dcdiag`: core diagnostic tests passed.
- `dcdiag /test:dns`: DNS diagnostic test passed.
- `Resolve-DnsName AD-DC01.adlab.test`: resolved to `192.168.1.10`.
- `Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.adlab.test`: returned the domain-controller locator record.

<!-- Screenshot: Services console showing AD-related services running. -->
<!-- Screenshot placeholder: ../images/setup/ad-services-running.png — Active Directory services. -->

<!-- Screenshot: dcdiag summary showing successful tests. -->
<!-- Screenshot placeholder: ../images/setup/dcdiag-check.png — DCDIAG verification. -->

<!-- Screenshot: dcdiag /test:dns successful result. -->
<!-- Screenshot placeholder: ../images/setup/dcdiag-dns-check.png — DNS diagnostic verification. -->

## 9. Configure and join a Windows client (next milestone)

<badge>Pending</badge>

The domain controller is deployed and validated. The next phase is to create a Windows 11 Pro client VM on the same lab network.

Planned steps:

1. Create a Windows 11 Pro VM in VirtualBox.
2. Connect it to the same lab network as `AD-DC01`.
3. Configure its DNS server as `192.168.1.10`.
4. Verify that the client can resolve `adlab.test` and `AD-DC01.adlab.test`.
5. Join the client to the `adlab.test` domain using an authorized domain account.
6. Restart and sign in with a domain account.
7. Verify the client domain membership and domain-controller connectivity.

<!-- Add client VM and domain-join screenshots here after completing this milestone. -->

## Completion status

- [x] Windows Server 2022 installed
- [x] Hostname configured as `AD-DC01`
- [x] Static IPv4 configured
- [x] AD DS role installed
- [x] New forest `adlab.test` created
- [x] DNS validated
- [x] Domain controller health checks passed
- [ ] Windows 11 Pro client joined to the domain
