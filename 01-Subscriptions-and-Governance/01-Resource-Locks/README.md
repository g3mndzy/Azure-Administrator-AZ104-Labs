# Lab 01: Creating Azure Resource Locks

## Project Overview

This lab demonstrates how Azure resource locks can be used to protect cloud infrastructure from accidental deletion and unauthorized resource modifications.

An Ubuntu virtual machine is deployed and used to test two types of Azure management locks: Delete and Read-only.

## Objectives

- Deploy a Linux virtual machine in Azure.
- Configure and manage Azure resource locks.
- Understand the difference between Delete and Read-only locks.
- Validate resource protection by testing restricted operations.
- Remove resource locks when administrative changes are required.

## Technologies Used

- Microsoft Azure
- Azure Virtual Machines
- Azure Resource Groups
- Azure Resource Manager (ARM)
- Azure Resource Locks
- Ubuntu Server

## Virtual Machine Configuration

| Configuration | Setting |
|---|---|
| Virtual Machine | WhizlabVM |
| Operating System | Ubuntu Server |
| VM Size | B2s |
| Security Type | Trusted Launch |
| Disk Type | Standard SSD |
| Storage Redundancy | LRS |
| Availability | No infrastructure redundancy |

## Implementation

### Step 1: Access the Azure Portal

- Signed into the Azure Portal using the provided lab environment.
- Verified access to the assigned Azure subscription and resource group.

### Step 2: Deploy a Virtual Machine

- Configured an Ubuntu Server virtual machine.
- Selected the B2s instance size.
- Enabled Trusted Launch security.
- Configured a Standard SSD for OS storage.
- Deployed the virtual machine and verified successful provisioning.

### Step 3: Configure a Delete Lock

- Navigated to the virtual machine's management settings.
- Created a resource lock named WhizDel.
- Selected the Delete lock type.
- Attempted to delete the virtual machine to validate resource protection.

### Step 4: Configure a Read-Only Lock

- Created an additional resource lock named WhizRead.
- Selected the Read-only lock type.
- Tested resource restrictions to understand how Read-only locks protect infrastructure from modification and deletion.

### Step 5: Remove Resource Locks

- Located both resource locks.
- Removed the Delete and Read-only locks.
- Verified that the resource locks were successfully removed.

## Testing and Validation

| Test | Expected Result |
|---|---|
| Delete VM with Delete lock | Blocked |
| Modify VM with only Delete lock | Allowed with appropriate permissions |
| Delete VM with Read-only lock | Blocked |
| Modify VM with Read-only lock | Blocked |
| Remove resource locks | Allowed with appropriate permissions |

## Key Takeaways

- Azure resource locks provide an additional layer of infrastructure protection.
- Delete locks prevent resource deletion while permitting authorized modifications.
- Read-only locks prevent resource deletion and modification through the Azure management plane.
- Locks applied at the resource group or subscription level are inherited by resources within that scope.
- Resource locks complement Azure Role-Based Access Control (RBAC).

## Real-World Application

Organizations can implement Azure resource locks to protect critical production infrastructure, such as virtual machines, databases, storage accounts, and virtual networks, from accidental deletion or configuration changes.

This helps reduce operational risks and maintain infrastructure availability.

## Lab Environment Photos




## References

- [Microsoft Learn - Lock Azure Resources](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
