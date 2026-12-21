

# Creating and Mounting an Azure File Share on a Windows Virtual Machine

## Overview

In this AZ-104 lab, I explored how Azure Files provides managed cloud-based file storage that can be accessed through the Server Message Block (SMB) protocol.

The lab involved provisioning a storage account, creating an Azure file share, uploading a file, deploying a Windows Server 2022 virtual machine, and mounting the file share as a network drive using PowerShell.

## Objectives

- Provision an Azure Storage account.
- Create and configure an Azure file share.
- Upload files to cloud-based file storage.
- Deploy a Windows Server virtual machine.
- Configure Network Security Group (NSG) rules for RDP connectivity.
- Test SMB connectivity over TCP port 445.
- Mount an Azure file share as a Windows network drive.
- Verify access to remotely stored files.

## Storage Account Configuration

| Setting | Configuration |
|---|---|
| Cloud Provider | Microsoft Azure |
| Region | East US |
| Performance | Standard |
| Redundancy | Locally-redundant storage (LRS) |
| Storage Service | Azure Files |
| File Share Name | `myfile123` |
| Access Tier | Hot |
| File Sharing Protocol | SMB |

## Virtual Machine Configuration

| Setting | Configuration |
|---|---|
| Virtual Machine Name | `myWhizlabsVM1` |
| Region | West Europe |
| Operating System | Windows Server 2022 Datacenter - Azure Edition - Gen2 |
| VM Size | Standard B2s |
| Security Type | Standard |
| OS Disk | Standard SSD |
| Boot Diagnostics | Disabled |
| Remote Access Protocol | RDP |
| RDP Port | TCP 3389 |
| SMB Port | TCP 445 |

## Implementation

### 1. Create an Azure Storage Account

I navigated to the Azure portal and created a storage account within my assigned resource group.

The storage account was configured with Standard performance and locally-redundant storage (LRS) in the East US region.

This storage account served as the foundation for hosting the Azure file share.

### 2. Create an Azure File Share

Within the storage account, I navigated to:

**Data storage → File shares → Create File Share**

I configured the following settings:

- File share name: `myfile123`
- Access tier: Hot

The Hot tier is suitable for frequently accessed files and workloads that require regular read and write operations.

### 3. Upload a File

I opened the newly created file share and selected the Upload option.

I uploaded a sample file from my local computer and used the Browse section to verify that it was present within the file share.

This file would later be used to test connectivity from the Windows virtual machine.

### 4. Deploy a Windows Virtual Machine

I provisioned a Windows Server 2022 virtual machine named `myWhizlabsVM1` in the West Europe region.

The virtual machine was configured with a Standard B2s instance size and a Standard SSD operating system disk.

The purpose of this virtual machine was to simulate a computer accessing a centralized cloud-based file share.

### 5. Configure Network Security Group Rules

After deploying the virtual machine, I navigated to its network settings and configured an inbound Network Security Group rule to allow Remote Desktop Protocol (RDP) connections.

| Setting | Configuration |
|---|---|
| Source | Service Tag |
| Source Service Tag | Internet |
| Destination | Any |
| Protocol | TCP |
| Destination Port | 3389 |
| Action | Allow |
| Priority | 100 |
| Rule Name | `myport_3389` |

This rule permitted remote desktop connections to the Windows virtual machine.

For production environments, RDP access should be restricted to trusted source IP addresses or provided through Azure Bastion rather than exposed to the entire internet.

### 6. Connect to the Windows Virtual Machine

I downloaded the RDP connection file from the Azure portal and used a Remote Desktop client to connect to the Windows Server virtual machine.

After authenticating with the administrator credentials, I opened Windows PowerShell with administrative privileges.

### 7. Test SMB Connectivity

I returned to the Azure file share in the Azure portal and selected:

**Connect → Show Script**

Azure generated a PowerShell script containing the necessary commands to test connectivity, configure authentication, and mount the file share.

The following PowerShell command illustrates how SMB connectivity is tested:

```powershell
Test-NetConnection -ComputerName "<storage-account-name>.file.core.windows.net" -Port 445
```

The expected output for a successful connection is:

```text
TcpTestSucceeded : True
```

TCP port 445 is used by the SMB protocol to provide network-based file sharing.

If this port is blocked, the Windows virtual machine will not be able to establish a direct SMB connection to the Azure file share.

### 8. Mount the Azure File Share

I executed the Azure-generated PowerShell script inside the Windows virtual machine.

The script was designed to authenticate to the storage account and persistently mount the Azure file share as the Z: network drive.

The following command illustrates the drive-mapping process:

```powershell
New-PSDrive -Name Z `
    -PSProvider FileSystem `
    -Root "\\<storage-account-name>.file.core.windows.net\myfile123" `
    -Persist
```

The Azure-generated script also handles the authentication configuration required for the connection.

Mounting the file share allows Windows applications and users to interact with cloud-hosted files through a familiar network drive.

### 9. Verify File Share Connectivity

To verify the connection, I used the following PowerShell commands:

```powershell
Z:
dir
```

The expected result was that the previously uploaded sample file would appear in the directory listing.

This verification demonstrates that files stored in Azure can be accessed remotely through the SMB protocol without manually downloading them from the Azure portal.

## Architecture

```text
Local Computer (macOS)
          |
          | RDP - TCP 3389
          v
Windows Server 2022 VM
     West Europe
          |
          | SMB - TCP 445
          v
Azure Storage Account
       East US
          |
          v
Azure File Share
     myfile123
          |
          v
Mounted Network Drive (Z:)
```

## Understanding Azure Files

Azure Files is a fully managed cloud file-sharing service that allows applications, virtual machines, and authorized users to access centralized file storage.

Unlike traditional on-premises file servers, Azure Files reduces the need to maintain physical storage infrastructure and manually manage file server operating systems.

Azure file shares can be accessed by supported Windows, Linux, and macOS systems.

## Azure Files vs. Azure Blob Storage

| Feature | Azure Files | Azure Blob Storage |
|---|---|---|
| Storage Type | File storage | Object storage |
| Common Access Method | SMB or NFS | REST API and HTTPS |
| Mountable Network Drive | Yes | Not through native SMB |
| File System Structure | Files and directories | Objects within containers |
| Common Use Case | Shared organizational files | Backups, media, application data |
| Typical Endpoint | `file.core.windows.net` | `blob.core.windows.net` |

## Networking Concepts

| Protocol | Port | Purpose |
|---|---|---|
| RDP | TCP 3389 | Remotely administer a Windows virtual machine |
| SMB | TCP 445 | Access and mount network file shares |
| HTTPS | TCP 443 | Secure web and API communication |

RDP was used to remotely administer the Windows virtual machine, while SMB was used to establish connectivity between the virtual machine and Azure Files.

## Security Considerations

When implementing Azure Files in a production environment, administrators should consider the following security practices:

- Restrict RDP access to trusted IP addresses.
- Use Azure Bastion for secure virtual machine administration.
- Implement private endpoints for storage connectivity.
- Use identity-based authentication where supported.
- Apply the principle of least privilege.
- Protect and regularly rotate storage account access keys.
- Monitor file share activity and network connectivity.
- Configure backup and recovery policies.
- Avoid exposing authentication credentials in GitHub repositories.

## Real-World Applications

- Migrating on-premises file servers to Azure.
- Providing centralized file storage for employees.
- Supporting shared application data across virtual machines.
- Enabling hybrid cloud file-sharing environments.
- Replacing traditional network-attached storage solutions.
- Supporting legacy applications that require SMB file shares.

## Technologies Used

- Microsoft Azure
- Azure Storage Accounts
- Azure Files
- Azure Virtual Machines
- Windows Server 2022
- Azure Network Security Groups
- Windows PowerShell
- Remote Desktop Protocol (RDP)
- Server Message Block (SMB)
- macOS

## Skills Demonstrated

- Azure resource provisioning
- Cloud file storage administration
- Windows Server administration
- Network Security Group configuration
- Remote desktop connectivity
- PowerShell scripting
- SMB connectivity testing
- Network drive mapping
- Cloud migration fundamentals
- Storage and network security

## Key Takeaways

- Azure Files provides managed, centralized cloud file storage.
- SMB allows remote systems to access shared files over a network.
- TCP port 445 is required for direct SMB connectivity.
- Network Security Groups control network traffic to Azure resources.
- Azure file shares can be mounted as persistent Windows network drives.
- Cloud-based file shares can replace traditional on-premises file servers.
- Secure authentication and restricted network access are essential for enterprise deployments.

## Conclusion

This lab strengthened my understanding of Azure Files and how cloud-based file storage can integrate with Windows Server environments.

By provisioning Azure resources, configuring network connectivity, and mounting a file share using PowerShell, I explored a practical approach to migrating traditional file-sharing workloads into the cloud.

This experience also reinforced the relationship between cloud storage, networking, Windows administration, and security when implementing enterprise Azure infrastructure.
