# Creating and Testing an Azure Policy

## Overview

In this AZ-104 lab, I used Azure Policy to control where resources could be deployed within a resource group. I assigned the built-in **Allowed locations** policy, configured **UK South** as the only approved region, and tested the assignment by attempting to create a virtual network in two regions.

## Policy Configuration

| Setting | Value |
| --- | --- |
| Policy definition | Allowed locations |
| Assignment scope | Lab resource group |
| Policy enforcement | Enabled |
| Allowed region | UK South |
| Test resource | Virtual network named `myWhizVnet` |

## Implementation

### 1. Assign the policy

In the Azure portal, I opened **Policy → Definitions** and selected the built-in **Allowed locations** policy. I assigned it to my lab resource group, enabled enforcement, and selected **UK South** in the policy parameters.



### 2. Test a deployment outside the approved region

I attempted to create a virtual network named `myWhizVnet` in the same resource group using **[region tested]**. Azure denied the deployment because the selected region was outside the policy’s allowed locations.



### 3. Test a deployment in UK South

I retried the deployment in the same resource group with **UK South** selected. The virtual network deployed successfully.

## Results

| Test | Outcome |
| --- | --- |
| Deploy `myWhizVnet` outside UK South | Denied by Azure Policy |
| Deploy `myWhizVnet` in UK South | Deployment succeeded |

## What I Learned

The assignment scope determines where the policy applies, and the policy parameters define which regions are allowed. Testing both deployments helped me verify that the assignment enforced the location rule while still allowing deployments in the approved region.

This type of policy can help an organization standardize where teams deploy resources and support regional governance requirements.
