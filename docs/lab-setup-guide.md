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
![VirtualBox Windows Server VM configuration](../images/setup/server-vm-configuration.png)

<!-- Screenshot: Windows Server edition selection showing Desktop Experience. -->
![Windows Server installation edition](../images/setup/server-edition-selection.png)

<!-- Screenshot: First Windows Server desktop after sign-in. -->
![Windows Server initial desktop](../images/setup/server-first-login.png)

## 3. Configure the server name

The server was renamed to `AD-DC01`.

1. Open **Server Manager**.
2. Select **Local Server**.
3. Click the current computer name.
4. Select **Change** and enter `AD-DC01`.
5. Apply the change and restart when prompted.
6. Sign in again and confirm the new hostname.

<!-- Screenshot: Server Manager > Local Server showing AD-DC01. -->
![Server hostname](../images/setup/server-hostname.png)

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
![Static IPv4 configuration](../images/setup/static-ip-configuration.png)

<!-- Screenshot: ipconfig /all output confirming the server network settings. -->
![Server IP verification](../images/setup/server-ip-verification.png)

<!-- Screenshot: Successful ping to the pfSense gateway. -->
![Gateway connectivity test](../images/setup/gateway-ping.png)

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
![AD DS role selection](../images/setup/add-ad-ds-role.png)

<!-- Screenshot: AD DS role installation completed. -->
![AD DS role installation complete](../images/setup/ad-ds-installation-complete.png)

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
![New forest configuration](../images/setup/new-forest-configuration.png)

<!-- Screenshot: Domain Controller Options showing DNS and Global Catalog enabled and RODC disabled. -->
![Domain controller options](../images/setup/domain-controller-options.png)

<!-- Screenshot: Additional Options page showing ADLAB as the NetBIOS domain name. -->
![NetBIOS domain name](../images/setup/netbios-domain-name.png)

<!-- Screenshot: Prerequisite Check results. -->
![Promotion prerequisite check](../images/setup/promotion-prerequisite-check.png)

<!-- Screenshot: Promotion completion or restart prompt. -->
![Domain controller promotion complete](../images/setup/promotion-complete.png)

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
![DNS forward lookup zone](../images/setup/dns-forward-zone.png)

<!-- Screenshot: Resolve-DnsName host record result. -->
![DNS host record verification](../images/setup/dns-host-record-check.png)

<!-- Screenshot: LDAP SRV record lookup result. -->
![Active Directory SRV record verification](../images/setup/dns-srv-record-check.png)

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
![Domain identity verification](../images/setup/domain-identity-check.png)

<!-- Screenshot: Get-ADDomain and Get-ADForest output. -->
![Domain and forest information](../images/setup/domain-forest-check.png)

<!-- Screenshot: net share output showing SYSVOL and NETLOGON. -->
![SYSVOL and NETLOGON shares](../images/setup/domain-shares-check.png)

<!-- Screenshot: Successful nltest domain controller discovery. -->
![Domain controller discovery](../images/setup/domain-controller-discovery.png)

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
![Active Directory services](../images/setup/ad-services-running.png)

<!-- Screenshot: dcdiag summary showing successful tests. -->
![DCDIAG verification](../images/setup/dcdiag-check.png)

<!-- Screenshot: dcdiag /test:dns successful result. -->
![DNS diagnostic verification](../images/setup/dcdiag-dns-check.png)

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
