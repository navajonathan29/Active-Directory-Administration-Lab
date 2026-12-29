# Active Directory Lab Setup Guide

This guide documents the deployment and verification of a small Active Directory lab in Oracle VirtualBox. It covers the Windows Server 2022 domain controller, the `adlab.test` forest, DNS configuration, and a Windows 11 Pro client joined to the domain. The instructions and values below reflect the completed lab configuration.

## Table of Contents  
 - [1. Lab architecture and prerequisites](#1-lab-architecture-and-prerequisites)
 - [2. Create the Windows Server virtual machine](#2-create-the-windows-server-virtual-machine)
 - [3. Configure the server name](#3-configure-the-server-name)
 - [4. Configure a static IPv4 address](#4-configure-a-static-ipv4-address)
 - [5. Install Active Directory Domain Services](#5-install-active-directory-domain-services)
 - [6. Promote the server and create a new forest](#6-promote-the-server-and-create-a-new-forest)
 - [7. Validate DNS](#7-validate-dns)
 - [8. Verify the domain controller](#8-verify-the-domain-controller)
 - [9. Configure and join a Windows client](#9-configure-and-join-a-windows-client)
 - [Completion status](#completion-status)

## 1. Lab architecture and prerequisites

The lab uses a Windows Server 2022 virtual machine as the first domain controller for a new forest. A pfSense virtual machine provides the gateway for the isolated lab network. The domain controller and Windows client connect to the same VirtualBox Internal Network as the pfSense LAN interface.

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

The server uses the pfSense LAN gateway at `192.168.1.1`. In this lab, the server and client adapters are attached to the same named VirtualBox **Internal Network** as the pfSense LAN adapter. The Internal Network name must match exactly across those adapters. Do not select NAT for the domain controller or client when following this topology, because a separate NAT network would not place them on the pfSense LAN.

## 2. Create the Windows Server virtual machine

1. Open VirtualBox and create a new virtual machine.
2. Select the Windows Server 2022 ISO.
<img width="633" height="186" alt="image" src="https://github.com/user-attachments/assets/69d156a9-c019-4b02-8c50-87b3ab5434d6" />  
  
3. Assign 4 GB of memory and create a 50 GB virtual disk.
<img width="633" height="136" alt="image" src="https://github.com/user-attachments/assets/ded1faa3-154a-4dd4-90e9-2257e9413e81" />
<img width="626" height="259" alt="image" src="https://github.com/user-attachments/assets/89762959-e5cd-44ce-b6b9-f3ce7e604ef9" />

4. Connect the VM to the same VirtualBox **Internal Network** used by the pfSense LAN interface. This keeps the lab machines on the isolated lab segment while allowing pfSense to provide gateway services. Make sure the Internal Network name matches the one configured on pfSense. A separate NAT adapter is not the network design used in this lab.
<img width="760" height="283" alt="image" src="https://github.com/user-attachments/assets/f812ed2a-9bfb-4dec-8469-904db73c28a7" />


5. Start the VM and follow the Windows installation wizard.
6. Select **Windows Server 2022 Standard Evaluation (Desktop Experience)**.
<img width="681" height="507" alt="image" src="https://github.com/user-attachments/assets/65b7dd61-94ee-4b6f-9511-b9cb747eee29" />

7. Complete installation, set the local Administrator password, and sign in.
<img width="421" height="386" alt="image" src="https://github.com/user-attachments/assets/6f0df0e0-a7c2-4eb3-9970-cef478e00c34" />

Note: To "Press Ctrl+Alt+Delete to unlock", click input -> keyboard -> Insert Ctrl-Alt-Delete

## 3. Configure the server name

The server was renamed to `AD-DC01`.

1. Open **Server Manager**.
2. Select **Local Server**.
3. Click the current computer name.
4. Select **Change** and enter `AD-DC01`.
<img width="696" height="481" alt="image" src="https://github.com/user-attachments/assets/5de5f16e-63e0-4b3b-81f6-0b23267b914a" />
  
5. Apply the change and restart when prompted.
6. Sign in again and confirm the new hostname.
<img width="242" height="28" alt="image" src="https://github.com/user-attachments/assets/0d5501f9-6644-4667-a42f-1d48b6f363f1" />
  
## 4. Configure a static IPv4 address

A domain controller should use a stable IP address so clients can consistently locate its DNS and directory services. Before assigning the address, confirm that it is not already in use and is excluded from the pfSense DHCP pool or reserved for the domain controller.

| Setting | Value |
|---|---|
| IPv4 address | `192.168.1.10` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.1.1` |
| Preferred DNS server | `192.168.1.10` |

1. Open the Network Connections window by running `ncpa.cpl`.
<img width="409" height="225" alt="image" src="https://github.com/user-attachments/assets/5fdaaf98-2685-464f-8a8f-bde8bc4c0d20" />
  
2. Right-click the active Ethernet adapter and select **Properties**.
3. Open **Internet Protocol Version 4 (TCP/IPv4)**.
4. Select **Use the following IP address**.
5. Enter the IP address, subnet mask, and gateway from the table.
6. Set the preferred DNS server to `192.168.1.10`.
<img width="770" height="513" alt="image" src="https://github.com/user-attachments/assets/3792798f-f531-42e2-9b73-97fc3853ebde" />
  
7. Apply the settings.
8. Run `ipconfig /all` to confirm the configuration.
<img width="496" height="229" alt="image" src="https://github.com/user-attachments/assets/6749fe25-52fa-426a-bd08-eba30a70cd20" />
  
9. Test connectivity to the gateway with `ping 192.168.1.1`.
<img width="389" height="107" alt="image" src="https://github.com/user-attachments/assets/f8c89afd-fb43-4119-b8f9-07ce9701521f" />
  

## 5. Install Active Directory Domain Services

1. Open **Server Manager**.
2. Select **Manage > Add Roles and Features**.
<img width="300" height="171" alt="image" src="https://github.com/user-attachments/assets/5a0af04c-4229-4aee-93de-de2c6ff1c1ba" />
  
3. Choose **Role-based or feature-based installation**.
4. Select the local server, `AD-DC01`.
5. Select **Active Directory Domain Services**.
<img width="525" height="290" alt="image" src="https://github.com/user-attachments/assets/92b3a46d-c3af-4308-b8e4-e00f14cfa694" />
  
6. Accept the required features when prompted.
7. Continue through the wizard and select **Install**.
8. Wait for the role installation to complete.
<img width="489" height="402" alt="image" src="https://github.com/user-attachments/assets/7752afb2-e23d-4413-ba8c-0435d6d22e91" />
  

Installing the AD DS role does not automatically make the server a domain controller. The server must be promoted in the next section.

## 6. Promote the server and create a new forest

1. In Server Manager, select the notification flag.
2. Choose **Promote this server to a domain controller**.
<img width="341" height="317" alt="image" src="https://github.com/user-attachments/assets/d7e7d609-9e38-4807-b0e7-a7e4e29da502" />
  
3. Select **Add a new forest**.
4. Enter `adlab.test` as the root domain name.
<img width="631" height="255" alt="image" src="https://github.com/user-attachments/assets/539a45bc-1b54-4d2d-8f58-64ec46db00ea" />
  
5. On Domain Controller Options, leave **DNS Server** and **Global Catalog** enabled. Leave **Read Only Domain Controller (RODC)** disabled.
6. Set and securely retain a strong Directory Services Restore Mode (DSRM) password. DSRM is a special recovery mode used for certain Active Directory maintenance and recovery operations. Use a separate password from the domain Administrator account and store it securely.
<img width="634" height="345" alt="image" src="https://github.com/user-attachments/assets/77297b54-df68-48e1-9ce1-487013233fb6" />
  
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

`nslookup` may display `Server: Unknown` when the DNS server does not have a reverse (PTR) record for its own IP address. That message alone does not mean the forward lookup failed. Evaluate the returned answer and whether the query times out or returns an error. In this lab, the domain and domain-controller host lookups returned the expected DNS answer; the initial unknown-server preamble was not treated as a DNS failure.

<!-- Screenshot: DNS Manager showing the adlab.test forward lookup zone. -->
<!-- Screenshot: Resolve-DnsName host record result. -->
<!-- Screenshot: LDAP SRV record lookup result. -->


## 8. Verify the domain controller

The following checks were completed after promotion.

### Identity and domain information

| Command | Observed result |
|---|---|
| `whoami` | `adlab\\Administrator` |
| `echo %USERDOMAIN%` | `ADLAB` |
| `echo %LOGONSERVER%` | `\\AD-DC01` |
| `Get-ADDomain` | DNS root `adlab.test`; NetBIOS `ADLAB`; Infrastructure Master `AD-DC01.adlab.test` |
| `Get-ADForest` | Root domain `adlab.test` |
| `net share` | `SYSVOL` and `NETLOGON` shares present |
| `nltest /dsgetdc:adlab.test` | Domain controller discovery succeeded |

<!-- Screenshot: whoami, USERDOMAIN, and LOGONSERVER output. -->
<!-- Screenshot: Get-ADDomain and Get-ADForest output. -->
<!-- Screenshot: net share output showing SYSVOL and NETLOGON. -->
<!-- Screenshot: Successful nltest domain controller discovery. -->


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

## 9. Configure and join a Windows client

The domain controller is deployed and validated. The Windows 11 Pro client was created on the same lab network, configured to use the domain controller for DNS, joined to `adlab.test`, and verified with a domain sign-in.

1. Create a Windows 11 Pro VM in VirtualBox.
- Name the VM and attach the ISO file.  
  - Note: Choose Windows 11 Pro for OS Edition.  
<img width="622" height="254" alt="image" src="https://github.com/user-attachments/assets/b7021c1a-f0e4-444a-ad94-608d8f6a7a7c" />

  
- Allocate 4GB of RAM and 2 CPU cores  
<img width="621" height="141" alt="image" src="https://github.com/user-attachments/assets/c72b6e47-2892-4c4f-980a-15b1656f5c96" />  
  
- Create a 50GB Virtual Hard Disk  
<img width="618" height="233" alt="image" src="https://github.com/user-attachments/assets/bcdc52be-18f0-46d9-ac4b-263d7256f437" />
  
2. Connect it to the same lab network as `AD-DC01`.
<img width="566" height="255" alt="image" src="https://github.com/user-attachments/assets/faab4e60-53ac-46a4-80f7-c797a1b50081" />

3. Boot the VM and complete the initial Windows installation wizard.
- Note: When the VM displays the prompt to boot from the installation ISO, press a key before the prompt expires. Otherwise, the VM may continue to the next boot device instead of starting Windows Setup.  
<img width="1002" height="563" alt="image" src="https://github.com/user-attachments/assets/97bfdd2b-4911-4698-b544-086f588eafd9" />

- Rename the device to `AD-CLIENT01`
<img width="909" height="667" alt="image" src="https://github.com/user-attachments/assets/f1039394-85e3-472d-ace7-93701f9ea54a" />

- When asked **How would you like to set up this device?**, select **Set up for work or school**, then select **Next**.
  - At the Microsoft sign-in screen, select **Sign-in options**, then choose **Domain join instead**.
  - Create a local Windows account with a username and password. This does not join the computer to Active Directory during Windows setup; the domain join will be completed manually in a later step.
<img width="386" height="379" alt="image" src="https://github.com/user-attachments/assets/96dab6c6-3c9c-495f-9f61-f6b14a4bedfd" />


4. Configure the client's DNS server as `192.168.1.10`. The client received its IPv4 address automatically from pfSense; its DNS setting was changed manually so Active Directory DNS records are queried through the domain controller. 
On AD-CLIENT01:  
- Open Settings → Network & Internet → Ethernet.  
- Find DNS server assignment and click Edit.  
- Change the setting from Automatic (DHCP) to Manual.  
- Turn IPv4 on.  
- Enter:  
   - Preferred DNS: 192.168.1.10  
   - Alternate DNS: leave blank.  
- Click Save.  
<img width="481" height="601" alt="image" src="https://github.com/user-attachments/assets/57dcb6e5-fe2b-4838-9f88-f9be86a172d0" />
  
5. Verify client connectivity and DNS resolution before joining the domain. Run `ping 192.168.1.10` to check connectivity to the domain controller, then run `nslookup adlab.test` and `nslookup AD-DC01.adlab.test`. The expected host lookup result for `AD-DC01.adlab.test` is `192.168.1.10`. If `nslookup` displays `Server: Unknown` but returns the correct answer, that label alone is not a failure.
<img width="413" height="280" alt="image" src="https://github.com/user-attachments/assets/cc42985f-3a44-4b84-a3c3-4c5945135472" />
  

6. Join the client to the `adlab.test` domain using an authorized domain account.
- On AD-CLIENT01:
  - Open Settings -> System -> About.
  - Under *Related Links*, select **Domain or workgroup** (or **Advanced system settings**, then the Computer Name tab.)
  <img width="637" height="317" alt="image" src="https://github.com/user-attachments/assets/a0825a89-5295-4d98-a32a-0c119737b739" />
  
  - Click **Change**.
  - Under *Member of*, select **Domain**
  - Enter: `adlab.test`
  <img width="721" height="390" alt="image" src="https://github.com/user-attachments/assets/7c5aa726-0a23-44a7-85aa-7955784ab87c" />
  
  - Once Windows prompts you for credentials, use your administrator account: `ADLAB\Administrator`.
  <img width="443" height="351" alt="image" src="https://github.com/user-attachments/assets/dc4857e2-9aee-4ae1-9ee6-c131c44379a0" />
  
7. Restart the client and sign in with a domain account. At the sign-in screen, select **Other user** if necessary and enter `ADLAB\\Administrator`.
  - Click **Other User** and sign in with `ADLAB\Administrator`
<img width="389" height="523" alt="image" src="https://github.com/user-attachments/assets/7d3cbb80-fc49-42ee-af00-ec12fa51165c" />
  
8. Verify domain membership and the domain logon using Command Prompt. Run the following commands after signing in with the domain account:

| Command | Expected Output | 
| --- | --- |
| `whoami` | adlab\administrator |
| `echo %USERDOMAIN%` | `ADLAB` |
| `echo %LOGONSERVER%` | `\\\\AD-DC01` |

<img width="391" height="167" alt="image" src="https://github.com/user-attachments/assets/cdf700d4-99bb-48b8-8f47-95ad7bc83607" />

## Completion status

The setup and initial domain-join verification are complete. The checks below reflect the work performed in this lab.

- [x] Windows Server 2022 installed
- [x] Hostname configured as `AD-DC01`
- [x] Static IPv4 configured
- [x] AD DS role installed
- [x] New forest `adlab.test` created
- [x] DNS validated
- [x] Domain controller health checks passed
- [x] Windows 11 Pro client joined to `adlab.test`
- [x] Domain sign-in verified on `AD-CLIENT01` using `whoami`, `echo %USERDOMAIN%`, and `echo %LOGONSERVER%`
