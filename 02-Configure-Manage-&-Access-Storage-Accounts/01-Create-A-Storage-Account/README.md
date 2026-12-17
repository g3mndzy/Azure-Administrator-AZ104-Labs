

# Configuring Azure Storage Accounts and Storage Services

## Overview

In this AZ-104 lab, I configured an Azure Storage account and implemented two Azure storage services: Azure Blob Storage and Azure Files. I explored storage performance options, redundancy models, and access tiers to understand how organizations can balance availability, performance, and cost.

## Objectives

- Understand Azure Storage performance options.
- Compare Azure Storage redundancy models.
- Understand storage access tiers and their use cases.
- Deploy and configure an Azure Storage account.
- Create a blob container and upload an object.
- Create an Azure file share and upload a file.
- Validate the deployment and remove lab resources.

## Technologies Used

- Microsoft Azure
- Azure Portal
- Azure Storage Accounts
- Azure Blob Storage
- Azure Files

## Storage Account Configuration

| Setting | Configuration |
|---|---|
| Region | East US |
| Performance | Standard |
| Primary Service | Azure Blob Storage |
| Redundancy | Locally Redundant Storage (LRS) |
| Blob Container | mycontainer25 |
| File Share | myfile123 |
| File Share Access Tier | Hot |

## Implementation

### 1. Understanding Storage Performance

Azure Storage provides two primary performance options:

| Performance | Use Case |
|---|---|
| Standard | General-purpose storage for everyday workloads |
| Premium | High-performance workloads requiring low latency and high transaction rates |

For this lab, I selected Standard performance because the workload did not require advanced performance capabilities.

### 2. Understanding Storage Redundancy

Azure provides multiple redundancy options to protect data against infrastructure failures.

| Redundancy | Replication | Protection |
|---|---|---|
| LRS | Three copies within a single physical location | Hardware failures |
| ZRS | Across three availability zones | Availability zone failures |
| GRS | Across primary and secondary regions | Regional failures |
| GZRS | Across availability zones and a secondary region | Zone and regional failures |

I selected Locally Redundant Storage (LRS) for this lab because it provides basic data redundancy at a lower cost.

### 3. Understanding Blob Storage Access Tiers

Azure Blob Storage provides different access tiers based on data usage and retrieval requirements.

| Access Tier | Use Case |
|---|---|
| Hot | Frequently accessed data |
| Cool | Infrequently accessed data |
| Cold | Rarely accessed data that requires immediate retrieval |
| Archive | Long-term retention where immediate retrieval is not required |

Selecting the appropriate access tier helps organizations optimize storage costs based on workload requirements.

### 4. Creating a Storage Account

Using the Azure Portal, I created a storage account in the East US region with Standard performance and Locally Redundant Storage (LRS).


I reviewed the configuration and deployed the storage account.


### 5. Creating a Blob Container

Within the storage account, I navigated to Containers and created a blob container named `mystorageaccmendez`.

Blob containers are used to organize unstructured data such as images, documents, videos, and application files.



### 6. Uploading a Blob Object

I created a sample HTML file named `sample.html` containing the following code:

```html
<h1>This is a sample document!</h1>
```

I uploaded the HTML file to the blob container and verified that it was successfully stored.



### 7. Creating an Azure File Share

I navigated to Classic File shares within the storage account and created a file share named `myfile123` using the Hot access tier.

Azure Files provides managed file shares that can be accessed using supported file-sharing protocols, such as SMB.


### 8. Uploading a File

I uploaded a sample file to the Azure file share and verified that it was successfully stored.



### 9. Deployment Validation

I validated the storage account, blob container, file share, and uploaded files to confirm that the lab requirements were successfully completed.



### 10. Resource Cleanup

After completing the lab, I deleted the deployed Azure resources to prevent unnecessary charges.

## Azure Blob Storage vs. Azure Files

| Feature | Azure Blob Storage | Azure Files |
|---|---|---|
| Storage Type | Object storage | File storage |
| Access Method | REST API and HTTP/HTTPS | SMB, supported NFS configurations, and REST API |
| Common Use Cases | Backups, media, application data | Shared directories and enterprise file shares |

## Key Takeaways

- Azure Storage provides multiple storage services for different workload requirements.
- Redundancy configurations determine how data is replicated and protected against infrastructure failures.
- Access tiers help balance storage and retrieval costs.
- Azure Blob Storage is designed for object storage, while Azure Files supports traditional file-sharing workloads.
- Resource cleanup is important for effective cloud cost management.

## Skills Demonstrated

- Azure Storage administration
- Cloud resource provisioning
- Storage redundancy configuration
- Storage cost optimization
- Object storage management
- Azure file share management
- Cloud resource lifecycle management

## Lab Outcome

Successfully configured an Azure Storage account, deployed Azure Blob Storage and Azure Files, and demonstrated the ability to manage cloud storage resources through the Azure Portal.
