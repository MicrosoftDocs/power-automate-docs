---
title: Overview of using Microsoft Forms and Power Automate
description: Use Microsoft Forms in Power Automate. Pass response IDs to Get response details, select group forms, and check account requirements.
ms.subservice: cloud-flow
ms.custom:
  - ai-gen-docs-bap
  - ai-seo-date: 11/25/2026
ai-usage: ai-assisted
services: ''
suite: flow
documentationcenter: na
author: Dean-Haas
editor: ''
tags: ''
ms.topic: overview
ms.tgt_pltfrm: na
ms.workload: na
ms.date: 11/25/2026
ms.author: jamiller
ms.reviewer: cyanderson
search.audienceType: 
  - flowmaker
  - enduser
---

# Overview of flows with Microsoft Forms

Use the [Microsoft Forms](/connectors/microsoftforms/) connector in Power Automate to add a form to a flow. Do you need to record a purchase in your sales system when you receive an order form? Maybe you'd like to get an emailed notification when a customer submits a survey or a student turns in a quiz. These are a few examples of how using forms with Power Automate flows can eliminate manual data entry, simplify record keeping, and help you stay on top of your day.

Watch the following video to see how you can use a form in Power Automate.

>[!VIDEO https://learn-video.azurefd.net/vod/player?id=630b3153-e815-4f18-a372-d6cade5effee]

## Retrieve answers after a form response

In Power Automate, a trigger is an event that starts a run of a flow. Actions are the steps a flow takes in response to the trigger.

Use **When a new response is submitted** to start a flow, and **Get response details** to retrieve the answers for that response. The separate **Get form details** action retrieves information about the form, not a respondent's answers.

1. Add the Microsoft Forms **When a new response is submitted** trigger and select the form in **Form Id**.
1. Add the Microsoft Forms **Get response details** action.
1. In the action's **Form Id**, select the same form as the trigger.
1. In **Response Id**, select the **Response Id** dynamic content from the trigger.
1. Use the outputs of **Get response details** in subsequent actions, such as an email or a step that records the answers.

The trigger's response ID identifies which submission to retrieve; it isn't the response content itself.

## Check account and form selection requirements

The Microsoft Forms connector supports organizational accounts, not personal Microsoft accounts.

Group forms don't appear in the **Form Id** dropdown list. For a group form, enter its ID manually in both the trigger and **Get response details**. Open the form for editing and copy only the value after `FormId=` in its address, not the entire URL. For connector requirements and the available operations, see the [Microsoft Forms connector reference](/connectors/microsoftforms/).

:::image type="content" source="../media/forms/forms-trigger.png" alt-text="Screenshot of the Microsoft Forms trigger in the Power Automate canvas.":::

:::image type="content" source="../media/forms/forms-action.png" alt-text="Screenshot of the Microsoft Forms action in the Power Automate canvas.":::


[!INCLUDE[footer-include](../includes/footer-banner.md)]
