
# Managing Azure Storage Resources Using Azure Storage Explorer

## Overview

In this AZ-104 lab, I used Azure CLI and Azure Storage Explorer to provision and manage Azure Storage resources. I explored blob storage administration, file uploads, and Azure Queue Storage.

During the initial setup, I encountered software dependency and authentication issues on macOS, which provided additional experience in application troubleshooting and cross-platform cloud administration.

## Resource Configuration

| Configuration | Value |
| --- | --- |
| Operating System | macOS (Apple Silicon) |
| Subscription | PayG-Lab2 |
| Resource Group | rg_eastus_352803_1_179786949031 |
| Storage Account | storageaccountmendez3 |
| Region | East US |
| Storage Account Kind | StorageV2 |
| Performance | Standard |
| Redundancy | LRS |
| Blob Container | myblobcontainer |
| Storage Queue | myqueue |
| Management Tools | Azure CLI and Azure Storage Explorer |

## Implementation

### 1. Install Azure Storage Explorer

I downloaded the ARM64 version of Microsoft Azure Storage Explorer to support my Apple Silicon MacBook.

Azure Storage Explorer provides a graphical interface for managing Azure Storage resources across multiple subscriptions.

### 2. Connect to an Azure Subscription

I attempted to authenticate using my Azure lab credentials through Storage Explorer.

The authentication process uses Microsoft Entra ID to establish an authenticated connection to the assigned Azure subscription.

After authentication, the Explorer interface provides access to available storage accounts and their associated storage services.

### 3. Create an Azure Storage Account Using Azure CLI

I opened a Bash session within Azure Cloud Shell and identified the resource group assigned to my lab environment.

```bash
az group list --output table
```

I used the following Azure CLI command to provision a general-purpose v2 storage account.

```bash
az storage account create \
  --name storageaccountmendez3 \
  --resource-group rg_eastus_352803_1_179786949031 \
  --sku Standard_LRS \
  --kind StorageV2
```

The storage account was configured with Standard performance and Locally Redundant Storage (LRS).

### 4. Access the Storage Account

After provisioning the storage account, the next step was to refresh Azure Storage Explorer and locate the newly created resource within the assigned subscription.

A general-purpose v2 storage account supports four primary storage services:

- Blob Containers
- File Shares
- Queues
- Tables

### 5. Create a Blob Container

Within the Blob Containers section of Azure Storage Explorer, I configured a container named `myblobcontainer`.

The container provides a logical location for storing unstructured data, including documents, images, application files, and backups.

### 6. Upload Data to Blob Storage

Using the Upload Files feature in Azure Storage Explorer, a sample file can be transferred from the local macOS environment to the Azure blob container.

This demonstrates how administrators can manage cloud-hosted data through a graphical interface without manually executing command-line transfer operations.

### 7. Create an Azure Storage Queue

Within the Queues section of the storage account, I configured a queue named `myqueue`.

Azure Queue Storage supports asynchronous communication between application components by temporarily storing messages until a receiving application is ready to process them.

This allows distributed applications to operate independently and reduces dependencies between application components.

### 8. Validate Resource Deployment

The Azure portal provides an additional method for independently validating resources created through Azure CLI and Storage Explorer.

The validation process includes:

- Confirming storage account provisioning.
- Verifying blob container creation.
- Confirming the uploaded file is present.
- Verifying Azure Storage Queue creation.

## Troubleshooting and Lessons Learned

### Challenge 1: Missing .NET Runtime Dependency

After installing Azure Storage Explorer on macOS, I encountered an authentication library startup error.

```text
The authentication library used by Storage Explorer
has failed to start properly.

Hub Controller process exited prematurely
with exit code 131.
```

The error indicated that Storage Explorer required the .NET 10 runtime or could not locate a compatible installation.

To address this issue, I identified the required ARM64 version of the .NET 10 runtime for Apple Silicon.

The following commands can be used to verify the installed runtime and system architecture:

```bash
dotnet --list-runtimes
```

```bash
dotnet --info
```

This troubleshooting experience reinforced the importance of software dependencies, runtime compatibility, and processor architecture when configuring cross-platform applications.

### Challenge 2: Azure Storage Explorer Authentication Error

After encountering the runtime startup issue, I received a separate authentication error:

```text
Object reference not set to an instance of an object.
```

This indicated that the application encountered an internal error during the authentication process.

I investigated alternative authentication methods available within Azure Storage Explorer, including:

- Default Web Browser
- Integrated Sign-In
- Authentication Broker

Changing the authentication method provides a potential workaround when the application's default authentication process encounters compatibility issues.

This experience demonstrated the importance of distinguishing local application errors from Azure identity, subscription, and access permission issues.

## Azure Storage Services Comparison

| Storage Service | Purpose | Example Use Case |
| --- | --- | --- |
| Blob Storage | Unstructured object storage | Documents, images, and backups |
| Azure Files | Managed file shares | Shared application directories |
| Queue Storage | Asynchronous message storage | Background processing tasks |
| Table Storage | NoSQL structured data storage | Application metadata |

## Real-World Applications

Azure Storage Explorer can assist cloud administrators with:

- Managing cloud storage across multiple subscriptions.
- Uploading and downloading application data.
- Managing blob containers and file shares.
- Inspecting messages within storage queues.
- Troubleshooting storage and application integration issues.
- Performing routine cloud storage administration.

## Skills Demonstrated

- Azure CLI
- Azure Cloud Shell
- Azure Storage Explorer
- Azure Storage Account provisioning
- Microsoft Entra ID authentication
- Azure Blob Storage
- Azure Queue Storage
- Software dependency management
- Cross-platform cloud administration
- Application troubleshooting
- Runtime and architecture compatibility

## Key Takeaways

This lab demonstrated how Azure CLI and Azure Storage Explorer can complement each other when managing cloud storage resources. Azure CLI provides command-line provisioning capabilities, while Storage Explorer offers a centralized graphical interface for managing storage data.

The authentication challenges also strengthened my understanding of software dependencies, runtime compatibility, and troubleshooting applications across different operating systems.
