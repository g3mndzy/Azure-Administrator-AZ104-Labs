

# Configuring Anonymous Access to Azure Blob Storage

## Overview

In this AZ-104 lab, I explored how anonymous access is configured and managed within Azure Blob Storage. I created a storage account, configured a private blob container, uploaded an HTML document, and modified the container's access level to demonstrate how permissions affect public access to stored data.

## Objectives

- Create and configure an Azure Storage account.
- Configure anonymous access at the storage account level.
- Create a private blob container.
- Upload an HTML document to Azure Blob Storage.
- Test anonymous access using a blob URL.
- Modify container-level access permissions.
- Understand the security implications of anonymous access.

## Environment and Configuration

| Setting | Configuration |
|---|---|
| Cloud Provider | Microsoft Azure |
| Region | Central US |
| Performance | Standard |
| Redundancy | Locally-redundant storage (LRS) |
| Primary Service | Azure Blob Storage |
| Anonymous Access | Enabled at account level |
| Container Name | `mycontainer25` |
| Blob Name | `file1` |
| Initial Access Level | Private |
| Modified Access Level | Blob |

## Implementation

### 1. Create a Storage Account

I navigated to the Azure portal and created a storage account within my assigned resource group.

The storage account was configured with Standard performance and locally-redundant storage (LRS) in the Central US region.

Under the Security tab, I enabled **Allow enabling anonymous access on individual containers**.

This configuration allows anonymous access to be managed at the container level. However, enabling this setting does not automatically make the stored data publicly accessible.

### 2. Create a Private Blob Container

Within my storage account, I navigated to:

**Data storage → Containers → Create Container**

I created a container named `mycontainer25` and configured its access level as **Private (no anonymous access)**.

This configuration prevents unauthenticated users from accessing the contents of the container.

### 3. Create and Upload an HTML Document

Using a local text editor, I created a file called `file1`.

I uploaded the document to `mycontainer25` through the Azure portal.

After uploading the file, I reviewed its blob properties, including its URL and available editing options.

### 4. Test Unauthorized Blob Access

I copied the blob URL and attempted to access it through a new browser tab.

The URL followed the structure below:

```text
https://<storage-account-name>.blob.core.windows.net/mycontainer25/sample.html
```

Because the container was configured as private, anonymous access was denied, resulting in a resource-not-found error.

This demonstrated that possessing a blob's URL does not automatically grant permission to access its contents.

### 5. Modify the Container Access Level

I returned to the container within the Azure portal and selected **Change access level**.

I modified the access level from:

- **Private:** No anonymous access.

To:

- **Blob:** Anonymous read access for blobs only.

After saving the configuration, I refreshed the browser page to test anonymous access again.

The expected result was that the HTML document would become accessible directly through its URL without requiring authentication.

## Understanding Container Access Levels

| Access Level | Anonymous Blob Read Access | Anonymous Container Listing |
|---|---|---|
| Private | No | No |
| Blob | Yes | No |
| Container | Yes | Yes |

The Blob access level allows anonymous users to read individual blobs when they know their URLs. However, it does not allow anonymous users to list the contents of the container.

Anonymous access does not grant permission to upload, modify, or delete blobs.

## Architecture and Access Flow

### Before Modifying Permissions

```text
Anonymous User
      |
      v
   Blob URL
      |
      v
Azure Storage Account
      |
      v
Private Blob Container
      |
      v
Access Denied
```

### After Modifying Permissions

```text
Anonymous User
      |
      v
   Blob URL
      |
      v
Azure Storage Account
      |
      v
Blob-Level Anonymous Access
      |
      v
HTML Document Accessible
```

## Security Considerations

Although anonymous access can be useful for distributing publicly available content, improper configuration can expose sensitive organizational data.

Recommended security practices include:

- Disabling anonymous access unless explicitly required.
- Applying the principle of least privilege.
- Using Microsoft Entra ID for authentication.
- Implementing role-based access control (RBAC).
- Using Shared Access Signature (SAS) tokens for temporary, restricted access.
- Monitoring storage activity for unauthorized access.
- Maintaining private containers for confidential information.

## Real-World Applications

- Hosting publicly accessible images and documents.
- Distributing product documentation.
- Delivering public website assets.
- Protecting sensitive enterprise data.
- Troubleshooting storage authorization issues.
- Auditing cloud storage permissions.

## Technologies Used

- Microsoft Azure
- Azure Storage Account
- Azure Blob Storage
- Azure Portal
- HTML
- macOS

## Skills Demonstrated

- Azure Storage account provisioning
- Blob container administration
- Cloud access control
- Anonymous access configuration
- Storage security management
- Permission testing and troubleshooting
- Cloud security best practices

## Key Takeaways

- Storage account-level settings determine whether containers can permit anonymous access.
- Container-level permissions determine which resources anonymous users can read.
- A resource URL alone does not grant access to private data.
- Blob-level anonymous access is more restrictive than container-level anonymous access.
- Public access should only be enabled when there is a legitimate business requirement.

## Conclusion

This lab strengthened my understanding of Azure Blob Storage security and the relationship between storage account and container-level access controls.

By configuring private and anonymous access permissions, I explored how Azure administrators can manage data accessibility while maintaining confidentiality and reducing the risk of unintended data exposure.

This exercise also reinforced the importance of secure default configurations and the principle of least privilege when administering cloud storage resources.
