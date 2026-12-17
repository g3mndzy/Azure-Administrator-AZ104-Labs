

# Securing Azure Storage with Private Endpoints

## Overview

In this AZ-104 lab, I configured an Azure Storage account with a private endpoint to establish secure connectivity between a virtual machine and Azure Blob Storage. I disabled public network access, configured virtual networking, and verified private connectivity using DNS resolution and Microsoft Azure Storage Explorer.

## Objectives

- Create an Azure Virtual Network and subnet.
- Configure an Azure Storage account with a private endpoint.
- Disable public network access to the storage account.
- Deploy a Windows Server virtual machine.
- Verify private DNS resolution using PowerShell.
- Access Azure Blob Storage through a private endpoint.
- Understand how Azure Private Link improves network security.

## Technologies Used

- Microsoft Azure
- Azure Virtual Network (VNet)
- Azure Private Link
- Azure Private Endpoint
- Azure Blob Storage
- Azure Virtual Machines
- Azure Storage Explorer
- Windows Server
- PowerShell
- Remote Desktop Protocol (RDP)

## Resource Configuration

| Resource | Configuration |
|---|---|
| Region | West Europe |
| Virtual Network | whizNet1 |
| Subnet | SubnetA |
| Storage Performance | Standard |
| Storage Redundancy | GRS |
| Public Storage Network Access | Disabled |
| Private Endpoint | privateEndpoint |
| Storage Sub-resource | Blob |
| Virtual Machine | myWhizlabsVM1 |
| VM Size | Standard_B2s |
| Operating System | Windows Server |
| OS Disk | Standard SSD |

## Architecture

```mermaid
flowchart TD
    A[MacBook] -->|RDP| B
    subgraph VNet["Virtual Network: whizNet1"]
        subgraph Subnet["SubnetA"]
            B[Windows Server VM]
            C[Private Endpoint]
            B -->|Private IP Connectivity| C
        end
    end
    C -->|Azure Private Link| D[Azure Blob Storage]
    E[Public Storage Network] -. Access Disabled .-> D
```

## Implementation

### 1. Creating a Virtual Network

I created a virtual network named `whizNet1` in the West Europe region and configured a subnet named `SubnetA` to host the virtual machine and private endpoint.

![Virtual Network Configuration](screenshots/virtual-network.png)

### 2. Configuring a Storage Account

I deployed an Azure Storage account using Standard performance and Geo-redundant storage (GRS).

To restrict network access, I disabled public network access and configured a private endpoint for the Blob Storage sub-resource.

![Storage Account Networking](screenshots/storage-networking.png)

### 3. Configuring a Private Endpoint

I created a private endpoint named `privateEndpoint` and associated it with `SubnetA` within the virtual network.

The private endpoint provides a private IP address that resources within the virtual network can use to communicate with Azure Blob Storage through Azure Private Link.

![Private Endpoint Configuration](screenshots/private-endpoint.png)

### 4. Deploying a Virtual Machine

I deployed a Windows Server virtual machine named `myWhizlabsVM1` within the same virtual network and subnet as the private endpoint.

I connected to the virtual machine from my Mac using a Remote Desktop client.

![Virtual Machine Deployment](screenshots/virtual-machine.png)

### 5. Validating Private DNS Resolution

After connecting to the virtual machine, I used Windows PowerShell to verify DNS resolution for the storage account.

```powershell
nslookup <storage-account-name>.blob.core.windows.net
```

I verified that the storage account hostname resolved to a private IP address associated with the private endpoint.

This confirmed that private DNS resolution was functioning as intended.

![DNS Verification](screenshots/dns-verification.png)

### 6. Connecting to Azure Storage Explorer

I installed Microsoft Azure Storage Explorer on the Windows Server virtual machine and connected to the storage account using its connection string.

I successfully accessed the Blob Storage containers through the private endpoint while public network access remained disabled.

![Storage Explorer Connection](screenshots/storage-explorer.png)

### 7. Lab Validation

I validated the deployed resources and confirmed that private connectivity between the virtual machine and Azure Blob Storage was functioning successfully.

![Lab Validation](screenshots/lab-validation.png)

### 8. Resource Cleanup

After completing the lab, I deleted the deployed Azure resources to prevent unnecessary cloud charges.

## Security Considerations

- Disable public network access to reduce unnecessary exposure.
- Use private endpoints to establish private connectivity to Azure services.
- Configure private DNS resolution to support private endpoint connectivity.
- Protect storage account keys and connection strings.
- Prefer Microsoft Entra ID and role-based access control (RBAC) over shared keys when supported.
- Restrict RDP access or use Azure Bastion in production environments.

## Key Takeaways

- Azure Private Endpoints provide private IP connectivity to supported Azure services.
- Azure Private Link enables private communication between virtual networks and Azure services.
- DNS resolution plays an important role in private endpoint connectivity.
- Disabling public network access reduces a storage account's network exposure.
- Network connectivity and authentication are separate security controls.

## Skills Demonstrated

- Azure network administration
- Virtual network and subnet configuration
- Azure Private Link implementation
- Private endpoint configuration
- DNS troubleshooting
- Windows Server administration
- Cloud storage security
- Network connectivity validation

## Lab Outcome

Successfully implemented private connectivity between an Azure virtual machine and Azure Blob Storage, demonstrating how organizations can secure cloud storage resources and reduce public network exposure.
