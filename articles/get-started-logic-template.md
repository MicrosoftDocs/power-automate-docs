---
title: Get started from a template | Microsoft Docs
description: Learn how to create a cloud flow from any of many prebuilt templates.
services: ''
suite: flow
author: natalie-pienkowska
contributors:
  - natalie-pienkowska
  - kisubedi
  - v-aangie
ms.author: jamiller
ms.reviewer: cyanderson
ms.service: power-automate
ms.subservice: cloud-flow
ms.topic: get-started
ms.date: 05/12/2022
search.audienceType: 
  - flowmaker
  - enduser
ms.collection: get-started
ms.custom:
  - ai-gen-docs-bap
  - ai-seo-date: 11/25/2026
ai-usage: ai-assisted
---

# Create a cloud flow from a template in Power Automate

A good way to get started is to use a template that is suited to your organization's scenario. You can choose from a collection of templates to find the one that best matches your scenario. Search [all templates](https://make.powerautomate.com/templates/) or browse by category to find your scenario, and then follow the steps in the template to create a cloud flow from the template.

The following video gives insights into using templates to create your flows.

>[!VIDEO https://learn-video.azurefd.net/vod/player?id=b8ff0396-8bfb-44a7-821a-a9bc2e136bb0]

You can tweak templates by adding, editing, or removing triggers and actions to create your own flows. You can [copy paste actions](/business-applications-release-notes/april19/microsoft-flow/copy-paste-actions) in the same flow or across flows to speed up the your tweaks.

Create a cloud flow from one of many built-in templates that can, for example, send you a Slack message when your manager sends you an email in Microsoft 365.

>[!TIP]
>[Create a cloud flow from scratch](get-started-logic-flow.md) if you already have a process in mind and can't find a template for it.

Here, we follow an example that uses a template to create a flow that sends you a Slack message when your manager sends you an email in Microsoft 365.

## Prerequisites

To complete this example, you need accounts with access to the following:

- [Power Automate](https://make.powerautomate.com)
- Slack
- Microsoft 365

## Choose a template

1. Sign in to [Power Automate](https://make.powerautomate.com).

1. On the left-side navigation pane, select **Templates**.

1. Use the search bar to search for **slack manager** to find the **Send a message on Slack when my manager emails me** template, and then select it.

1. If you aren't signed into Office or Slack, select **Sign in**, and then follow the prompts.

1. After you confirm your connections, select **Continue**.

    Your flow opens in the cloud flows designer.

## Customize your flow

1. Select the trigger or action you want to customize, such as the email trigger whose filter you want to change.

    In the new designer, selecting a card opens its configuration pane. Use the **Parameters** tab to enter the values for that step. In the classic designer, configure the fields in the expanded card. Learn more in [Explore the cloud flows designer](flows-designer.md).

1. Review the actions for inputs that you need to supply.
  
    For example, the **Post message** action is expanded because you need to enter a channel, such as your *\@username*. You can also customize the message content. By default, the message contains just the subject, but you can include other information.

1. Near the top of the screen, specify a name for your flow, and then select **Create flow**.

1. If you're satisfied with your flow, select **Save**.

Now, when your manager sends you an email, you receive a Slack message that contains the information that you specified.

## Test the configured flow

Saving a flow doesn't verify that its connections and configured actions work together.

1. Select **Test** in the designer and follow the instructions for the trigger.
1. Generate an event that matches the trigger conditions. For this example, the email must match the manager-email trigger configuration.
1. Review the resulting run and inspect the trigger and action results.
1. Confirm that the message reached the Slack destination you configured.

If a step fails, review its run details and configuration before using the flow. For the designer's testing controls, see [Test a cloud flow](flows-designer.md#test-button).

## Related information

- [Troubleshoot a cloud flow](fix-flow-failures.md)
- [Use a template with Microsoft Dataverse](common-data-model-intro.md)
- [Get started with team flows and invite others to collaborate with you to design flows](create-team-flows.md)

[!INCLUDE[footer-include](includes/footer-banner.md)]
