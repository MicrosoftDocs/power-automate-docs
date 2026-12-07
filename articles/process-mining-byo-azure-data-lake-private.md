---
title: Bring your own network isolated Azure Data Lake Storage Gen2
description: Learn how to store and read event log data directly from network isolated Azure Data Lake Storage Gen2.
author: rosikm
contributors:
  - rosikm
  - v-aangie
  - cyrilanderson
ms.service: power-automate
ms.subservice: process-advisor
ms.topic: how-to
ms.date: 12/07/2026
ms.author: michalrosik
ms.reviewer: cyanderson
ms.custom:
  - bap-template
  - sfi-image-nochange
---

# Bring your own network isolated Azure Data Lake Storage Gen2

Onboarding your Azure Data Lake can be found in [Use your own Azure Data Lake Storage Gen2](process-mining-byo-azure-data-lake.md), but relates to storage accounts that are open to the public internet. To use Process Mining against network isolated Azure Data Lakes, follow the steps in this article.

## Prerequisites

Perform and verify your Azure Storage account is network isolated.

In the [Azure portal](https://portal.azure.com), go to the **Networking** tab for the storage account and proceed to set the following values.

These fields are expected to be permanently set:

- **Enabled from selected virtual networks and IP addresses**
- **Allow Azure services on the trusted services list to access this storage account** 

This field can be temporarily set:

- **Add your client IP address** 

The following screenshot shows the permanent and temporary fields.

:::image type="content" source="media/process-mining-byo-azure-data-lake-private/azure-portal-settings.png" alt-text="Screenshot of the storage account settings.":::

## Before you start

You need to run a PowerShell script to create a managed identity. This script needs to be run per environment.

The minimum required role to complete all steps is **Azure Subscription Owner** for the subscription that contains the storage account. The user must be an administrator on the environment that the policy will be connected.

- Install Azure CLI on your machine: https://aka.ms/InstallAzureCliWindows
- You need the following PowerShell modules. If you don't have them, open PowerShell and run the commands to install:
  - Azure Az PowerShell module: `Install-Module -Name Az`
  - Azure Az.Resources PowerShell module: `Install-Module -Name Az.Resources`
  - Power Platform admin PowerShell module: `Install-Module -Name Microsoft.PowerApps.Administration.PowerShell`
- Install Power Platform Enterprise Policies module: `Install-Module -Name Microsoft.PowerPlatform.EnterprisePolicies`
- Clone the [PowerPlatform-EnterprisePolicies repository on GitHub](https://github.com/microsoft/PowerPlatform-EnterprisePolicies) to a location where you can run PowerShell commands: `git clone https://github.com/microsoft/PowerPlatform-EnterprisePolicies.git`. Scripts are organized in subfolders under `Source`. Run scripts from its specific subfolder—for example, `Source\Microsoft.PowerPlatform.EnterprisePolicies\Public\Identity`.

## Create and enable a managed identity

1. Open Azure CLI with run as administrator and sign into your Azure subscription using the command: `az login`  Learn more in: [Sign in with Azure CLI](/cli/azure/authenticate-azure-cli)
1. (Optional) if you have multiple Azure subscriptions, make sure to run `Update-AzConfig -DefaultSubscriptionForLogin { Azure subscription id }` to update your default subscription.
1. From the `Source` folder run the following script, using your Azure subscription ID:

   ```powershell
   ./SetupSubscriptionForPowerPlatform.ps1 <subscription-id>
   ```

1. To create an enterprise policy, in PowerShell, import the Power Platform Enterprise Policies module and create the enterprise policy. The cmdlet registers the required resource providers for the subscription:

   ```powershell
   Import-Module Microsoft.PowerPlatform.EnterprisePolicies
   New-IdentityEnterprisePolicy -SubscriptionId <subscription-id> -ResourceGroupName <resource-group-name> -PolicyName <enterprise-policy-name> -PolicyLocation <location>
   ```
  
   Fill in your specific values for:
   
   - Azure subscription ID
   - Azure resource group name
   - Preferred enterprise policy name
   - Azure resource group location

1. To enable an enterprise policy, in PowerShell, import the Power Platform Enterprise Policies module and enable the enterprise policy. The cmdlet registers the required resource providers for the subscription:

   ```powershell
   Import-Module Microsoft.PowerPlatform.EnterprisePolicies
   Enable-Identity -EnvironmentId <environment-id> -PolicyArmId "/subscriptions/<subscription-id>/resourceGroups/<resource-group-name>/providers/Microsoft.PowerPlatform/enterprisePolicies/<enterprise-policy-name>"
   ```

   Fill in the specific values for:
   
   - Environment ID
   - Azure resource group name
   - Preferred enterprise policy name

> [!NOTE]
> Only one managed identity can be associated to a Dataverse environment at a time. If another is connected to the same environment, then the previous association is lost.

## Add the managed identity

Once the managed identity is successfully created, add it through Access Control (IAM).

1. In the Azure portal, go to the Storage account.
1. On the navigation pane to the left, select **Access Control (IAM)**.
1. In the **Add** dropdown list, select **Add role assignment**.
1. Under **Role**, search for and select **Storage Blob Data Contributor**.
1. Under **members**, select **Managed identity** and then select **Select members**.
1. In the **Subscription** dropdown list, locate your subscription name.
1. In the **Managed identity** dropdown list, find and select **Microsoft.powerplatform/enterprisepolicies**.
1. In the **Select** dropdown list, locate the identity you created. It uses the name you used in the **NewEnterprisePolicyName** in the PowerShell script.
1. Select **Select** and then **Review** + **assign**.

## Troubleshooting

If you get the error message, **Couldn't connect to container** in the [Connection Setup screen](process-mining-byo-azure-data-lake.md), you need to have the owner of the storage account and the person who initially established the connection share the **datalakefolder** record with you in the respective org in Dataverse.  

:::image type="content" source="media/process-mining-byo-azure-data-lake-private/error.png" alt-text="Screenshot of the error message when connecting to the container.":::

To fix this error, go to **[your_org_url]/main.aspx?app=d365default&forceUCI=1&pagetype=entitylist&etn=datalakefolder**, replacing **[your_org_url]** with the real value.

To find **[your_org_url]**:

1. In the Power Automate environments, go to the Process Mining homepage.
1. Select **Ctrl** + **Alt** + **A**.
1. In **Instance url**, find **[your_org_url]**.
1. Go to **[your_org_url]/main.aspx?app=d365default&forceUCI=1&pagetype=entitylist&etn=datalakefolder** and replace ***[your_org_url]*** with the real value.

For example: `https://org0a00aab.crm10.dynamics.com/main.aspx?app=d365default&forceUCI=1&pagetype=entitylist&etn=datalakefolder`

Once the right page is loaded, do the following steps:

1. From the table, select the appropriate **data lake folder** record.
1. At the top of the screen, select **Share**.
1. To search for the user to add, select **Add User/Team**.
1. Select **Share**.
