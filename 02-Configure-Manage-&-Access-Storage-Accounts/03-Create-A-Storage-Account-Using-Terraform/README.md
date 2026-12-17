# Deploying an Azure Storage Account Using Terraform

## Overview

In this AZ-104 lab, I used Terraform to deploy an Azure Storage Account through Infrastructure as Code (IaC). I created a Terraform configuration file in Visual Studio Code and used Azure Cloud Shell to initialize the Azure provider and deploy the resource within an existing resource group.

## Lab Objectives

- Understand Infrastructure as Code (IaC).
- Configure the Azure Resource Manager provider.
- Reference an existing Azure resource group.
- Deploy an Azure Storage Account using Terraform.
- Verify the successful deployment in the Azure portal.

## Resource Configuration

| Configuration | Value |
| --- | --- |
| Infrastructure as Code Tool | Terraform |
| Provider | HashiCorp AzureRM |
| Provider Version | 3.0.0 |
| Resource | Azure Storage Account |
| Account Tier | Standard |
| Replication Type | Locally Redundant Storage (LRS) |
| Deployment Environment | Azure Cloud Shell (Bash) |

## Implementation

### 1. Create the Terraform Configuration

I created a `main.tf` file in Visual Studio Code to define the Azure provider, reference an existing resource group, and configure the storage account.

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "3.0.0"
    }
  }
}

provider "azurerm" {
  features {}
  skip_provider_registration = true
}

data "azurerm_resource_group" "rg" {
  name = "rg_eastus_352803_1_179753957641"
}

resource "azurerm_storage_account" "storage" {
  name                     = "mywhizstoragegayle"
  resource_group_name      = data.azurerm_resource_group.rg.name
  location                 = data.azurerm_resource_group.rg.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```


### 2. Initialize Terraform

I uploaded the `main.tf` configuration file to Azure Cloud Shell and executed the following command to download the required Azure provider and initialize the working directory.

```bash
terraform init
```

### 3. Deploy the Storage Account

I executed the following command to generate an execution plan and apply the Terraform configuration.

```bash
terraform apply
```

After reviewing the proposed changes, I entered `yes` to confirm the deployment.

### 4. Verify the Deployment

I navigated to the existing resource group in the Azure portal and verified that the storage account was successfully created with the specified configuration.



### 5. Resource Cleanup

After completing the lab, I deleted the deployed storage account to prevent unnecessary Azure charges.

## Skills Demonstrated

- Infrastructure as Code (IaC)
- Terraform configuration using HCL
- Azure resource provisioning
- Azure Storage Account configuration
- Azure Cloud Shell
- Referencing existing infrastructure using Terraform data sources
- Infrastructure deployment and validation

## Key Takeaways

This lab demonstrated how Terraform can automate Azure resource provisioning instead of relying on manual configuration through the Azure portal. Infrastructure as Code allows organizations to create consistent, repeatable, and version-controlled infrastructure deployments, reducing manual configuration errors and improving operational efficiency.
