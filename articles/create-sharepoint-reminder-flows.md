---
title: Create a reminder flow in Power Automate for SharePoint items
description: Create flows in Power Automate that remind you of due dates for SharePoint items.
suite: flow
author: HeatherOrt
ms.service: power-automate
ms.subservice: cloud-flow
ms.topic: how-to
ms.date: 11/25/2026
ms.author: heortaol
ms.reviewer: cyanderson
ms.custom:
  - ai-gen-docs-bap
  - ai-seo-date: 11/25/2026
ai-usage: ai-assisted
---

# SharePoint remind me

Lists created with Microsoft Lists and SharePoint libraries allow you to define custom metadata columns to track dates. With Power Automate's integration with SharePoint, you can easily create reminder flows, based on DateTime columns in SharePoint. With reminder flows, you receive a personal email alert a predetermined number of days in advance of a date on any document or item in SharePoint.

## Prerequisites

- Access to Microsoft SharePoint Online.
- A list or library with a Date and Time column visible in the current view.
- Access to Power Automate.

> [!NOTE]
> This feature isn't available for GCC, GCC High, DOD, or other sovereign clouds.

[!INCLUDE [sharepoint-detailed-docs](includes/sharepoint-detailed-docs.md)]

## Create a reminder flow

 1. [Create a list in Microsoft Lists](https://support.office.com/article/Create-a-list-in-SharePoint-0D397414-D95F-41EB-ADDD-5E6EFF41B083) with at least one DateTime column in the current view.
 1. Select **Automate** > **Set a reminder**, and then select the date column you want to use.

    **Date deactivated** is the example column in the following screenshot. Select your own column name rather than looking for a column with that exact name.

    > [!NOTE]
    > **Set a reminder** appears when a Date and Time column is shown in the current view. If the command is missing, check the column's type and add it to the view.

    > [!div class="mx-imgBorder"]
    > ![Screenshot of how to select a reminder flow.](media/create-sharepoint-reminder-flows/select-reminder-flow.png "Select a reminder flow")

1. Optionally, you might need to sign into the services that this Power Automate template uses.
     
1. When the required connections show green check marks, select **Continue**.

1. Provide a **Flow name** and the number of days prior to the DateTime column entry when you want to receive the reminder alert on the **Set a reminder** card.

    > [!div class="mx-imgBorder"]
    > ![Screenshot of how to set reminder flow details.](media/create-sharepoint-reminder-flows/set-reminder-details.png "Set reminder flow details")

1. On the **Set a reminder** card, select **Create**.

1. You receive the following message, indicating that the flow was created.

    > [!div class="mx-imgBorder"]
    > ![Screenshot of the reminder flow created.](media/create-sharepoint-reminder-flows/success.png "Reminder flow created")

## Confirm reminders received

You receive a reminder via email, based on the **Remind me this many day(s) in advance** entry you made on the **Set a reminder** flow you created earlier. 

## Edit your flow

The reminder flow is like any other flow, so you can access and edit it through [Power Automate](https://make.powerautomate.com).

## Related information

- Getting started with [Power Automate](https://make.powerautomate.com).
- Set a [reminder flow](https://support.office.com/article/set-a-reminder-flow-23c0e172-1fc1-4ac8-a9db-cd0b81d634d8) in SharePoint.




[!INCLUDE[footer-include](includes/footer-banner.md)]
