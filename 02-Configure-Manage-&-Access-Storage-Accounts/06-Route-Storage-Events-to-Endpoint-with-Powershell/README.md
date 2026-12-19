
# Event-Driven Azure Blob Storage Using Azure Event Grid

## Overview

In this AZ-104 lab, I explored event-driven architecture by integrating Azure Blob Storage, Azure Event Grid, and Azure App Service. I used Azure PowerShell to provision cloud resources, deploy a web application as a webhook endpoint, and configure an Event Grid subscription to route storage events.

This lab demonstrates how cloud services can automatically communicate and respond to changes without requiring continuous polling or manual intervention.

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
| Blob Container | gridcontainer |
| Sample File | gridTestFile.txt |
| Deployment Environment | Azure Cloud Shell (PowerShell) |

## Architecture

```mermaid
flowchart LR
    A[Blob Upload] --> B[Azure Blob Storage]
    B --> C[Azure Event Grid]
    C --> D[Event Subscription]
    D --> E[Webhook Endpoint]
    E --> F[Azure App Service]
```

## Implementation

### 1. Create an Azure Storage Account

I opened Azure Cloud Shell using PowerShell and defined variables for the assigned resource group, deployment region, and storage account name.

```powershell
$resourceGroup = "rg_centralus_352803_1_179763773869"
$location = "centralus"
$storageName = "storageaccountmendez"
```

I created a general-purpose v2 storage account with Standard performance, Locally Redundant Storage, Hot access tier, and anonymous blob access disabled.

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

I stored the storage account context for subsequent storage operations.

```powershell
$ctx = $storageAccount.Context
```

### 2. Deploy a Message Endpoint

I configured an Azure App Service web application named `gayle-azure-events` using a pre-built ARM template provided by Microsoft through GitHub.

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

The ARM template provisions the following components:

- An Azure App Service plan to provide computing resources.
- An Azure App Service web application.
- Application source code for receiving and displaying Event Grid notifications.

The web application serves as the destination for incoming storage event messages.

### 3. Configure a Webhook Endpoint

I defined the webhook endpoint where Azure Event Grid will send event notifications.

```powershell
$endpoint = "https://$sitename.azurewebsites.net/api/updates"
```

The endpoint provides a specific HTTP destination for event messages.

The application's main URL allows users to view notifications, while the `/api/updates` endpoint receives event data programmatically.

The webhook URL must match the actual default domain assigned to the deployed App Service.

### 4. Create an Event Grid Subscription

I retrieved the resource ID of the storage account to identify the event source.

```powershell
$storageId = (Get-AzStorageAccount `
  -ResourceGroupName $resourceGroup `
  -AccountName $storageName).Id
```

I configured a webhook destination object.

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

The subscription allows Event Grid to route storage events to the web application's webhook endpoint.

### 5. Validate the Event Subscription

Event Grid sends a subscription validation event to the configured endpoint to verify that it can receive event notifications.

The deployed web application contains code that responds to the validation request.

### 6. Create a Blob Container

I configured a blob container named `gridcontainer` using the storage account context.

```powershell
$containerName = "gridcontainer"

New-AzStorageContainer `
  -Name $containerName `
  -Context $ctx
```

### 7. Upload a File and Trigger an Event

I created a sample text file.

```powershell
echo $null >> gridTestFile.txt
```

I uploaded the sample file to the blob container using PowerShell.

```powershell
Set-AzStorageBlobContent `
  -File gridTestFile.txt `
  -Container $containerName `
  -Context $ctx `
  -Blob gridTestFile.txt
```

Uploading the file generates a Microsoft.Storage.BlobCreated event.

The event is routed through Azure Event Grid to the configured webhook endpoint.

### 8. Verify Event Delivery

The Event Grid Viewer application provides visibility into incoming event notifications.

Event notification data includes:

- Event type
- Event ID
- Event timestamp
- Source resource
- Blob URL
- Event-specific metadata

Receiving the BlobCreated event confirms successful communication between Azure Blob Storage, Azure Event Grid, and Azure App Service.

## Troubleshooting

During the deployment process, I encountered several command syntax and resource configuration issues.

| Issue | Cause | Resolution |
| --- | --- | --- |
| ParserError | Bash command syntax was executed within PowerShell. | Used the appropriate Azure PowerShell cmdlet and parameter syntax. |
| Forbidden | Incorrect resource group name was specified. | Retrieved the assigned resource group and corrected the configuration. |
| PowerShell Continuation Prompt | PowerShell interpreted the deployment command as incomplete. | Cancelled the unfinished command and used a single-line deployment command. |

To identify the correct resource group, I executed:

```powershell
Get-AzResourceGroup | Select-Object ResourceGroupName, Location
```

I updated the resource group variable with the correct name:

```powershell
$resourceGroup = "rg_centralus_352803_1_179763773869"
```

This troubleshooting experience reinforced the importance of verifying resource identifiers, deployment scope, and command syntax.

## Security Considerations

- Disabled anonymous public access to blobs.
- Used HTTPS for webhook communication.
- Configured webhook subscription validation.
- Scoped the event subscription to the designated storage account.

## Real-World Applications

Event-driven architecture can be used to automate cloud workflows such as:

- Processing newly uploaded documents.
- Triggering malware scanning workflows.
- Initiating data processing pipelines.
- Sending storage activity notifications.
- Integrating cloud storage with serverless applications.
- Automatically processing application logs and security events.

## Skills Demonstrated

- Azure PowerShell
- Azure Cloud Shell
- Azure Blob Storage
- Azure Event Grid
- Azure App Service
- ARM template deployment
- Webhook endpoint configuration
- Event subscription management
- Event-driven architecture
- Cloud infrastructure automation
- Deployment troubleshooting

## Key Takeaways

This lab demonstrated how Azure Event Grid supports event-driven communication between cloud services. By configuring an event subscription and webhook endpoint, storage activities can automatically generate notifications and trigger downstream workflows.

I also strengthened my understanding of infrastructure automation using Azure PowerShell, ARM template deployments, resource configuration, and troubleshooting command-line deployment issues.
