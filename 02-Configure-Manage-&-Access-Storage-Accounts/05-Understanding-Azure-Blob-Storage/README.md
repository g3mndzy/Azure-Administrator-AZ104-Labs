
# Managing Azure Blob Storage Access Tiers

## Overview

In this AZ-104 lab, I explored Azure Blob Storage access tiers by configuring two storage accounts with different default access tiers. I also tested changing an individual blob from the Hot tier to the Archive tier and initiating rehydration to restore access to its contents.

This lab demonstrates how organizations can manage storage costs by selecting appropriate access tiers based on data accessibility requirements and usage frequency.

## Lab Objectives

- Deploy Azure Storage Accounts with different access tiers.
- Configure Locally Redundant Storage (LRS).
- Create blob containers and upload sample files.
- Understand the differences between Hot, Cool, and Archive tiers.
- Modify the access tier of an individual blob.
- Initiate blob rehydration from the Archive tier.

## Resource Configuration

| Configuration | Storage Account 1 | Storage Account 2 |
| --- | --- | --- |
| Region | East US | Central US |
| Performance | Standard | Standard |
| Redundancy | LRS | LRS |
| Default Access Tier | Cool | Hot |
| Container | mycontainer25 | mycontainer23 |

## Implementation

### 1. Create a Cool Tier Storage Account

I created an Azure Storage Account in the East US region with Standard performance and Locally Redundant Storage (LRS).

Under the Advanced settings, I configured Cool as the default access tier.

The Cool tier is designed for infrequently accessed data that still needs to remain readily available.


### 2. Create a Blob Container and Upload Data

I created a blob container named `mycontainer25` and uploaded a sample file from my local computer.

I verified that the uploaded blob inherited the storage account's default Cool access tier.



### 3. Create a Hot Tier Storage Account

I deployed a second Azure Storage Account in the Central US region with Standard performance and Locally Redundant Storage (LRS).

I configured Hot as the default access tier.

The Hot tier is designed for frequently accessed data and generally provides lower access costs in exchange for higher storage costs.



### 4. Upload Data to the Hot Tier

I created a blob container named `mycontainer23` and uploaded a sample file.

I verified that the uploaded blob inherited the Hot access tier from the storage account.



### 5. Change the Blob Access Tier to Archive

Using the Change tier option within the Azure portal, I modified the individual blob's access tier from Hot to Archive.


The Archive tier provides low storage costs for long-term retention of rarely accessed data. However, archived blob contents cannot be accessed directly until the blob is rehydrated.

After changing the access tier, I tested the availability of the blob by attempting to download and view its contents.


### 6. Rehydrate the Archived Blob

To restore access to the archived data, I initiated blob rehydration using the following settings:

| Configuration | Value |
| --- | --- |
| Source Tier | Archive |
| Destination Tier | Hot |
| Rehydration Priority | High |



Rehydration restores archived data to an online access tier. Unlike switching between online tiers, rehydration is an asynchronous operation that requires processing time before the blob becomes accessible.

### 7. Validate Blob Accessibility

Once rehydration completes, the blob's access tier returns to Hot, allowing its contents to be viewed and downloaded again.


## Azure Blob Storage Access Tier Comparison

| Access Tier | Access Frequency | Storage Cost | Access Cost | Availability |
| --- | --- | --- | --- | --- |
| Hot | Frequent | Higher | Lower | Online |
| Cool | Infrequent | Lower | Higher | Online |
| Archive | Rare | Lowest | Higher retrieval costs | Offline |

## Real-World Applications

- Hot Tier: Frequently accessed application files and active business data.
- Cool Tier: Infrequently accessed backups and historical records.
- Archive Tier: Long-term retention, compliance records, and rarely accessed historical data.

## Skills Demonstrated

- Azure Storage Account provisioning
- Azure Blob Storage administration
- Storage access tier management
- Cloud storage cost optimization
- Locally Redundant Storage (LRS)
- Blob lifecycle management concepts
- Data archiving and rehydration
- Azure resource configuration and validation

## Key Takeaways

This lab demonstrated how Azure Blob Storage access tiers allow organizations to balance storage costs with data accessibility requirements. Frequently accessed data can remain in the Hot tier, while less frequently accessed data can be moved to lower-cost storage tiers.

I also gained an understanding of the availability limitations associated with archived data and the rehydration process required to restore access to it.
