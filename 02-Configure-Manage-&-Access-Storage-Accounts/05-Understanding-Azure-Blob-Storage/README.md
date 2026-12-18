# Managing Azure Blob Storage Access Tiers

## Overview

In this AZ-104 lab, I configured two Azure Storage Accounts with different default access tiers to explore cloud storage cost optimization, data accessibility, and blob rehydration. I also explored how changing an individual blob's access tier affects its availability.

## Resource Configuration

| Configuration | Storage Account 1 | Storage Account 2 |
| --- | --- | --- |
| Storage Account Name | storageaccountmendez | storageaccountmendez2 |
| Region | East US | Central US |
| Performance | Standard | Standard |
| Redundancy | LRS | LRS |
| Default Access Tier | Cool | Hot |
| Container | mycontainer25 | container23 |
| Uploaded File | file1.txt | file2.txt |

## Implementation

### 1. Create a Cool Tier Storage Account

I created a storage account named `storageaccountmendez` in the East US region with Standard performance and Locally Redundant Storage (LRS).

Under the Advanced settings, I configured Cool as the default access tier to support infrequently accessed data.



### 2. Create a Blob Container and Upload Data

I created a blob container named `mycontainer25` and uploaded a sample file named `file1.txt` from my local computer.

I verified that the uploaded blob inherited the Cool access tier from the storage account.



### 3. Create a Hot Tier Storage Account

I created a second storage account named `storageaccountmendez2` in the Central US region with Standard performance and Locally Redundant Storage (LRS).

Under the Advanced settings, I configured Hot as the default access tier to support frequently accessed data.



### 4. Create a Container and Upload Data

Within `storageaccountmendez2`, I created a blob container named `container23` and uploaded a sample file named `file2.txt`.

I verified that the uploaded blob inherited the Hot access tier from the storage account.



### 5. Change the Blob Access Tier to Archive

Using the Change tier option in the Azure portal, I changed the access tier of `file2.txt` from Hot to Archive.

The Archive tier is designed for long-term retention of rarely accessed data and provides lower storage costs. However, archived blob contents cannot be viewed or downloaded until they are rehydrated.

Changing the access tier of `file2.txt` does not modify the storage account's default Hot access tier.



### 6. Rehydrate the Archived Blob

To restore access to `file2.txt`, I initiated rehydration using the following settings:

| Configuration | Value |
| --- | --- |
| Blob | file2.txt |
| Source Tier | Archive |
| Destination Tier | Hot |
| Rehydration Priority | High |



Rehydration is an asynchronous operation that restores archived data to an online access tier.

Once rehydration completes, the file becomes available for viewing and downloading again.



## Access Tier Comparison

| Access Tier | Access Frequency | Storage Cost | Availability |
| --- | --- | --- | --- |
| Hot | Frequent | Higher | Online |
| Cool | Infrequent | Lower | Online |
| Archive | Rare | Lowest | Offline |

## Skills Demonstrated

- Azure Storage Account provisioning
- Azure Blob Storage administration
- Storage access tier management
- Cloud storage cost optimization
- Locally Redundant Storage (LRS)
- Blob-level configuration
- Data archiving and rehydration
- Azure resource validation

## Key Takeaways

This lab demonstrated how Azure Blob Storage access tiers allow organizations to balance storage costs with data accessibility requirements.

I gained an understanding of how individual blobs inherit default access tiers, how blob-level access tiers can be modified independently of storage account settings, and how archived data can be restored through rehydration.

