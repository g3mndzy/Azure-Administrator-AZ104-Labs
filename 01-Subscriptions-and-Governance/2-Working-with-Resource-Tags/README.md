
# Azure Virtual Machine Deployment and Resource Tagging

## Objective

Deploy a Windows Server virtual machine in Azure, apply a resource tag,
and verify that the tag can be used to find the VM within its resource group.

## Lab Configuration

| Setting | Value |
| --- | --- |
| Region | East US |
| Virtual machine name | `resizeVM` |
| Operating system | Windows Server |
| VM size | `Standard_B1s` |
| OS disk type | Standard SSD |
| Resource tag | `Department=IT` |

## Lab Steps

1. Deploy the Windows Server VM in the lab-provided resource group.
2. Open the VM's **Tags** page, add `Department` as the name and `IT`
   as the value, and apply the tag.
3. Return to the resource group and filter its resources by `Department=IT`.
4. Confirm that `resizeVM` appears in the filtered results.
5. Run the Whizlabs validation check and record the result before cleanup.
6. Delete the resources created for the lab and verify their removal.

## Verification

- **Tag check:** Confirm that `Department=IT` appears on the VM's Tags page.
- **Filter check:** Confirm that `resizeVM` appears when the resource group
  is filtered by `Department=IT`.
- **Whizlabs validation:** [Add your result here.]

## Takeaway

Azure tags are key-value pairs that help teams organize and find resources.
This lab uses a department tag to identify a VM assigned to IT. In a larger
environment, consistent department tags can also help teams group costs
by department.
