# 03 — Client Network and Domain Join

## Project Overview

This section documents the deployment and network configuration of the Windows 11 client virtual machine and its integration into the Active Directory domain.

The goal was to establish communication between the client and domain controller, verify DNS resolution, and successfully join the client to the domain `ad.sterlingtech.test`.

## Step 1 — Windows 11 Client Download

Obtained the Windows 11 installation media to create the client virtual machine.

![Windows 11 Client Download](../03-Client-Network-and-Domain-Join/01-windows-11-client-download.png)

*Figure 1. Windows 11 client installation media.*

## Step 2 — Client Virtual Machine Setup

Created the Windows 11 client virtual machine in Oracle VirtualBox.

![Client VM Setup](../03-Client-Network-and-Domain-Join/02-client-vm-setup.png)

*Figure 2. Windows 11 client virtual machine setup.*

## Step 3 — Client Network Configuration

Configured the client network settings for communication with the domain controller.

![Client Network Configuration](../03-Client-Network-and-Domain-Join/03-client-network-configuration.png)

*Figure 3. Client network configuration.*

## Step 4 — Client System Configuration

Reviewed the Windows 11 client system configuration.

![Client System Configuration](../03-Client-Network-and-Domain-Join/04-client-system-configuration.png)

*Figure 4. Windows 11 client system configuration.*

## Step 5 — Client Adapter Settings

Configured the network adapter settings for the isolated lab network.

![Client Adapter Settings](../03-Client-Network-and-Domain-Join/05-client-adapter-settings.png)

*Figure 5. Client network adapter settings.*

## Step 6 — Client Setup Dialog

Reviewed the client setup configuration during deployment.

![Client Setup Dialog](../03-Client-Network-and-Domain-Join/06-client-setup-dialog.png)

*Figure 6. Windows 11 client setup.*

## Step 7 — Client Network Adapter

Verified the client network adapter configuration.

![Client Network Adapter](../03-Client-Network-and-Domain-Join/07-client-network-adapter.png)

*Figure 7. Client network adapter configuration.*

## Step 8 — Windows 11 Network Settings

Reviewed the Windows 11 network settings.

![Windows 11 Network Settings](../03-Client-Network-and-Domain-Join/08-client-windows-11-network.png)

*Figure 8. Windows 11 network configuration.*

## Step 9 — Client Connectivity Test

Tested network connectivity between the Windows 11 client and the domain controller.

![Client Connectivity Test](../03-Client-Network-and-Domain-Join/09-client-connectivity-test.png)

*Figure 9. Client-to-domain-controller connectivity test.*

## Step 10 — Client DNS Lookup

Performed a DNS lookup to verify that the domain name could be resolved.

![Client DNS Lookup](../03-Client-Network-and-Domain-Join/10-client-dns-lookup.png)

*Figure 10. DNS lookup for the Active Directory domain.*

## Step 11 — Client DNS Verification

Verified DNS configuration and domain name resolution from the client.

![Client DNS Verification](../03-Client-Network-and-Domain-Join/11-client-dns-verification.png)

*Figure 11. Client DNS verification.*

## Step 12 — Client Domain Discovery Test

Tested the client's ability to discover the Active Directory domain controller through DNS.

![Client Domain Discovery](../03-Client-Network-and-Domain-Join/12-client-domain-discovery-test.png)

*Figure 12. Active Directory domain controller discovery.*

## Step 13 — Domain Join Confirmation

Joined the Windows 11 client to the Active Directory domain.

![Domain Join Confirmation](../03-Client-Network-and-Domain-Join/13-domain-join-confirmation.png)

*Figure 13. Successful domain join confirmation.*

## Step 14 — Domain Join Settings

Reviewed the domain membership settings on the Windows 11 client.

![Domain Join Settings](../03-Client-Network-and-Domain-Join/14-domain-join-settings.png)

*Figure 14. Windows 11 domain membership settings.*

## Step 15 — Domain Join Restart

Restarted the client to complete the domain join process.

![Domain Join Restart](../03-Client-Network-and-Domain-Join/15-domain-join-restart.png)

*Figure 15. Client restart following domain membership configuration.*

---

## Section 3 Complete

The Windows 11 client was configured on the isolated lab network and successfully joined to the `ad.sterlingtech.test` Active Directory domain.

Network connectivity and DNS resolution were tested to verify communication between the client and domain controller.
