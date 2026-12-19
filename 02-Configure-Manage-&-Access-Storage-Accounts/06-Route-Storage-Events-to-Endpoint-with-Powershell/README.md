# Event-Driven Azure Blob Storage Using Azure Event Grid

## Overview

In this AZ-104 lab, I implemented an event-driven architecture using Azure Blob Storage, Azure Event Grid, and Azure App Service. I used Azure PowerShell to provision cloud infrastructure, deploy a web application using an ARM template, and establish an Event Grid subscription to route storage events to a webhook endpoint.

Throughout the implementation, I encountered several challenges related to command syntax, resource group configuration, deployment execution, and blob container identification. Troubleshooting these issues strengthened my understanding of Azure resource management, cloud automation, and service integration.

## Lab Objectives

- Provision Azure resources using Azure PowerShell.
- Deploy a web application using an ARM template.
- Configure a webhook endpoint.
- Create and validate an Azure Event Grid subscription.
- Generate storage events through blob uploads.
- Troubleshoot cloud deployment and event delivery issues.

## Resource Configuration

| Configuration | Value |
| --- | --- |
| Resource Group | rg_centralus_352803_1_179763773869 |
| Storage Account | storageaccountmendez |
| Region | Central US |
| Storage Account Kind | StorageV2 |
| Performance | Standard |
| Redundancy | LRS |
| Access Tier | Hot |
| Anonymous Blob Access | Disabled |
| Web Application | gayle-azure-events |
| App Service Plan | viewerhost |
| App Service SKU | B1 |
| Event Subscription | gridBlobQuickStart |
| Event Destination | Webhook |
| Blob Container | container25 |
| Deployment Environment | Azure Cloud Shell (PowerShell) |

## Architecture

```mermaid
flowchart TD
    A[Azure PowerShell] --> B[Upload Blob]
    B --> C[Azure Blob Storage]
    C --> D[BlobCreated Event]
    D --> E[Azure Event Grid]
    E --> F[Event Subscription]
    F --> G[HTTPS Webhook Endpoint]
    G --> H[Azure App Service]
    H --> I[Event Grid Viewer]
```

## Implementation

### 1. Create an Azure Storage Account

I opened Azure Cloud Shell using PowerShell and defined variables for the resource group, deployment region, and storage account name.

```powershell
$resourceGroup = "rg_centralus_352803_1_179763773869"
$location = "centralus"
$storageName = "storageaccountmendez"
```

I provisioned a general-purpose v2 storage account with Standard performance, Locally Redundant Storage, and Hot access tier.

```powershell
$storageAccount = New-AzStorageAccount `
  -ResourceGroupName $resourceGroup `
  -Name $storageName `
  -Location $location `
  -SkuName Standard_LRS `
  -Kind StorageV2 `
  -AccessTier Hot `
  -AllowBlobPublicAccess $false
```

I stored the storage account context to perform subsequent storage operations.

```powershell
$ctx = $storageAccount.Context
```

### 2. Deploy a Web Application Using an ARM Template

I deployed a pre-built Event Grid Viewer application using an Azure Resource Manager template provided by Microsoft through GitHub.

```powershell
$sitename = "gayle-azure-events"

New-AzResourceGroupDeployment `
  -ResourceGroupName $resourceGroup `
  -TemplateUri "https://raw.githubusercontent.com/Azure-Samples/azure-event-grid-viewer/master/azuredeploy.json" `
  -siteName $sitename `
  -hostingPlanName viewerhost `
  -branch "main" `
  -sku "B1"
```

The deployment provisioned an App Service plan and a web application designed to receive and display Event Grid notifications.

The deployment returned the following application URL:

```text
https://gayle-azure-events.azurewebsites.net
```

### 3. Configure a Webhook Endpoint

I retrieved the resource ID of the storage account to identify the event source.

```powershell
$storageId = (Get-AzStorageAccount `
  -ResourceGroupName $resourceGroup `
  -AccountName $storageName).Id
```

I configured the web application's webhook endpoint.

```powershell
$endpoint = "https://$sitename.azurewebsites.net/api/updates"
```

The webhook endpoint provides a specific destination where Event Grid can deliver event notifications.

### 4. Create an Event Grid Subscription

I created a webhook destination object.

```powershell
$obj = New-AzEventGridWebHookEventSubscriptionDestinationObject `
  -EndpointUrl $endpoint
```

I then configured an Event Grid subscription scoped to the storage account.

```powershell
New-AzEventGridSubscription `
  -EventSubscriptionName gridBlobQuickStart `
  -Destination $obj `
  -Scope $storageId
```

I verified the subscription through the Azure portal and confirmed the following:

- Subscription name: gridBlobQuickStart
- Endpoint type: WebHook
- Event types: Includes Microsoft.Storage.BlobCreated
- Provisioning state: Succeeded

Azure also created a system topic associated with the storage account.

### 5. Configure the Blob Container

I used a blob container named `container25` instead of the original container name specified in the lab instructions.

```powershell
$containerName = "container25"
```

The container serves as the destination for uploaded files that generate storage events.

### 6. Generate a Storage Event

To test the event-driven workflow, I prepared a sample text file.

```powershell
Set-Content -Path eventtest.txt `
  -Value "Testing Azure Event Grid"
```

The following command uploads the file to the configured blob container.

```powershell
Set-AzStorageBlobContent `
  -File eventtest.txt `
  -Container $containerName `
  -Context $ctx `
  -Blob eventtest.txt
```

The upload is intended to generate a Microsoft.Storage.BlobCreated event, which Event Grid routes to the webhook endpoint.

### 7. Validate Event Delivery

I used PowerShell to verify the blob container and its contents.

```powershell
Get-AzStorageBlob `
  -Container $containerName `
  -Context $ctx
```

I also inspected the storage account's Event Subscriptions page to verify the subscription configuration and review available Event Grid metrics.

These metrics include:

- Published Events
- Matched Events
- Delivered Events
- Delivery Failures

These measurements help identify whether an event was generated, matched by a subscription, and successfully delivered to its destination.

## Troubleshooting and Lessons Learned

### Challenge 1: Bash and PowerShell Syntax Errors

During the initial deployment, I attempted to execute Azure CLI commands formatted for Bash within Azure PowerShell.

This resulted in multiple parser errors:

```text
Missing expression after unary operator '--'.
```

I identified that Bash and PowerShell use different command structures and line continuation characters.

To resolve the issue, I switched to the appropriate Azure PowerShell cmdlet and used a single-line command to eliminate formatting issues.

This experience reinforced the importance of understanding the execution environment before running cloud automation commands.

### Challenge 2: Incorrect Resource Group and Forbidden Error

After correcting the PowerShell syntax, I encountered an authorization error:

```text
New-AzStorageAccount:
Operation returned an invalid status code 'Forbidden'
```

I initially specified a resource group name that did not match the resource group assigned to my lab environment. Additional attempts also contained incorrect characters in the resource group name.

To troubleshoot the issue, I retrieved the resource groups available to my account.

```powershell
Get-AzResourceGroup |
  Select-Object ResourceGroupName, Location
```

I identified the correct resource group:

```text
rg_centralus_352803_1_179763773869
```

After updating the resource group variable with the exact name, I was able to proceed with the storage account deployment.

This demonstrated the importance of resource scope, accurate resource identifiers, and understanding permission boundaries within Azure.

### Challenge 3: Incomplete PowerShell Deployment Command

While deploying the App Service through an ARM template, PowerShell displayed the continuation prompt:

```text
>>
```

This indicated that PowerShell considered the command incomplete rather than actively executing the deployment.

I cancelled the unfinished command using Control + C, corrected the syntax, and resubmitted the deployment command as a single line.

The deployment subsequently returned the App Service endpoint.

This experience taught me how to distinguish an incomplete command from an active cloud deployment.

### Challenge 4: Incorrect Blob Container Reference

When attempting to verify the uploaded data, I received the following error:

```text
Get-AzStorageBlob:
Can not find the container 'gridcontainer'.
```

The original lab instructions referenced a container named `gridcontainer`, but my actual container was named `container25`.

I also learned that the storage account name and blob container name are separate resource identifiers and cannot be used interchangeably.

I corrected the container reference:

```powershell
$containerName = "container25"

Get-AzStorageBlob `
  -Container $containerName `
  -Context $ctx
```

Referencing the correct container eliminated the container-not-found error.

### Challenge 5: Missing Event Notifications

Although the Event Grid subscription was successfully provisioned, the Event Grid Viewer initially displayed no event notifications.

Rather than redeploying the entire infrastructure, I investigated each component of the architecture separately:

1. Verified the App Service deployment.
2. Confirmed the webhook endpoint matched the deployed application URL.
3. Verified the Event Grid subscription provisioning state.
4. Confirmed that the BlobCreated event type was enabled.
5. Identified the correct blob container.
6. Prepared a new file upload to generate a fresh event.
7. Reviewed Event Grid metrics to investigate event publication and delivery.

This process helped distinguish successful infrastructure provisioning from successful end-to-end application functionality.

It also highlighted that an Event Grid subscription can be configured correctly while event generation, delivery, or application-level display still requires troubleshooting.

## Implementation Status

| Component | Status |
| --- | --- |
| Storage Account | Successfully deployed |
| App Service Deployment | Successfully deployed |
| Webhook Endpoint | Configured |
| Event Grid System Topic | Created |
| Event Grid Subscription | Succeeded |
| Blob Container | Identified |
| End-to-End Event Notification | Pending final verification |

## Security Considerations

- Disabled anonymous public blob access.
- Used HTTPS for webhook communication.
- Scoped the Event Grid subscription to the designated storage account.
- Used authenticated Azure PowerShell operations.
- Verified resource identifiers before performing deployment operations.

## Real-World Applications

Event-driven cloud architecture can support workflows such as:

- Automated malware scanning of uploaded files.
- Processing newly uploaded business documents.
- Triggering serverless applications.
- Initiating data processing pipelines.
- Generating storage activity notifications.
- Automating cloud security and monitoring workflows.

## Skills Demonstrated

- Azure PowerShell
- Azure Cloud Shell
- Azure Blob Storage
- Azure Event Grid
- Azure App Service
- ARM template deployment
- Webhook configuration
- Event-driven architecture
- Infrastructure automation
- Resource scope management
- Cloud deployment troubleshooting
- Event delivery monitoring
- Root cause analysis

## Key Takeaways

This lab strengthened my understanding of event-driven cloud architecture and how Azure services communicate through event subscriptions and webhook endpoints.

Beyond configuring the infrastructure, I gained practical experience troubleshooting command syntax errors, authorization failures, incorrect resource identifiers, and event delivery issues.

The challenges I encountered reinforced the importance of validating each infrastructure component independently rather than assuming that a successful deployment guarantees a fully functioning application.
