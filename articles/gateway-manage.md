---
title: Learn to manage on-premises data gateways | Microsoft Docs
description: View and install an on-premises data gateway in Power Automate.
services: ''
suite: flow
documentationcenter: na
author: v-aangie
editor: ''
tags: ''

ms.service: power-automate
ms.subservice: cloud-flow
ms.topic: how-to
ms.tgt_pltfrm: na
ms.workload: na
ms.date: 11/25/2026
ms.author: angieandrews
ms.reviewer: cyanderson
ms.custom:
  - ai-gen-docs-bap
  - ai-seo-date: 11/25/2026
ai-usage: ai-assisted
search.audienceType: 
  - flowmaker
  - enduser
---

# Manage an on-premises data gateway in Power Automate

Install and manage an on-premises data gateway to securely integrate a variety of cloud-based apps with your on-premises data and apps through Power Automate.

Data gateways connect cloud flows to on-premises data sources. They aren't the supported connectivity method for desktop flows. For desktop-flow machines, see [Switch from gateways to direct connectivity](desktop-flows/manage-machines.md#switch-from-gateways-to-direct-connectivity).

With a gateway, you can connect to on-premises data over the following connections.

* Apache Impala
* BizTalk Server
* Custom connectors that you create
* DB2
* File System
* Http with Microsoft Entra ID
* Informix
* MySQL
* Oracle Database
* PostgreSQL
* SAP ERP
* SharePoint
* SQL Server
* Teradata

> [!IMPORTANT]
> Microsoft SharePoint data gateways now support both HTTP and HTTPS traffic.

## Prerequisites

* The user name and password that you used to [sign up](sign-up-sign-in.md) for Power Automate.
* Administrative permissions on a gateway.

  You have these permissions by default for each gateway that you install. Also, an administrator of another gateway can grant you these permissions for that gateway.
* A license that supports gateways. For more information, see the “Connectivity” section of the [pricing page](https://make.powerautomate.com/pricing/).

> [!TIP]
> You can create a gateway and an on-premises connection for [any environment](environments-overview-maker.md).

## Install a gateway

To install a gateway, follow the steps in [Install an on-premises data gateway](/data-integration/gateway/service-gateway-install). Install the gateway in standard mode because the _on-premises data gateway (personal mode)_ is available only for Power BI.

## View your gateways

Use the Power Platform admin center to administer your gateways:

1. Sign in to the [Power Platform admin center](https://admin.powerplatform.microsoft.com/).
1. Select **Manage**.
1. Under **Data**, select **Data (preview)**.
1. Select the gateway cluster you want to manage.

Gateway administrators can manage gateways for which they have administrative access. Microsoft Entra Global Administrators and Fabric Administrators can also use **Tenant administration** to switch to a tenant-wide view. You don't need to make every gateway user a tenant administrator. For available roles and operations, see [On-premises data gateway management](/power-platform/admin/onpremises-data-gateway-management).

## Cluster your gateways

You can create [high availability clusters of on-premises data gateway installations](/data-integration/gateway/service-gateway-high-availability-clusters) to avoid single points of failure in accessing on-premises data resources.

By default, Power Automate uses the primary gateway in the cluster. If the primary gateway isn't available, the service switches to the next gateway in the cluster, and so on.

Once you've set up a gateway cluster, you can allow traffic to be distributed across all gateways in the cluster.

Follow these steps to distribute your traffic across your gateways:

1. Open **Manage** > **Data (preview)** in the Power Platform admin center.
1. Select your gateway cluster, and then select **Settings**.
1. Select **Distribute requests across all active gateways in this cluster**.
1. Save your changes.

For more information, see [Understand gateways](gateway-reference.md).

<!-- Image references -->
[1]: ./media/manage-gateway/view-gateways.png
