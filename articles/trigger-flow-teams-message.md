---
title: Trigger a cloud flow from any message in Microsoft Teams
description: Create an instant flow from a Microsoft Teams message with the For a selected message trigger. Review the environment and sharing requirements.
services: ''
suite: flow
documentationcenter: na
author: natalie-pienkowska
contributors:
  - natalie-pienkowska
  - kartikraop
  - v-aangie
ms.author: jamiller
ms.reviewer: cyanderson
editor: ''
tags: ''
ms.service: power-automate
ms.subservice: cloud-flow
ms.topic: how-to
ms.tgt_pltfrm: na
ms.workload: na
ms.date: 11/25/2026
ms.custom:
  - ai-gen-docs-bap
  - ai-seo-date: 11/25/2026
ai-usage: ai-assisted
---

# Trigger a cloud flow from any message in Microsoft Teams

You can use messages to trigger processes in Teams. For example, you might use a Teams message as a starting point to create a work item in Azure DevOps or create a sales opportunity in Dynamics 365.

Use the **For a selected message** trigger in the Teams connector to trigger a cloud flow directly from within Teams.

## Create the flow

You can start with a template from a Teams message. This route opens templates that use the **For a selected message** trigger.

Flows created through the Workflows app are in your organization's default environment. Check the app requirements for each task:

- **Create or manage flows in the Workflows app**: Your Teams administrator must enable **Workflows**. For creation options, see [Create flows in Microsoft Teams](teams/teams-app-create.md).
- **Run a flow from a message**: The **For a selected message** trigger requires the **Power Automate Actions** app to be unblocked in the Teams admin center. See the [Microsoft Teams connector requirements](/connectors/teams/#known-issues-and-limitations-with-triggers).

1. Sign in to [Microsoft Teams](https://teams.microsoft.com).
1. On a message, select **More options** (**...**).
1. Select **More actions** > **Create new action**.
1. Select a template and set up its required connections.
1. Select **Next** and provide the parameters the template requires.
1. Complete setup and check for the confirmation that the flow was created.

Before distributing a message-triggered flow, review the default-environment and sharing requirements in [Known issues and limitations](#known-issues-and-limitations). Creating the flow doesn't automatically share it with everyone in the conversation.

The **For a selected message** trigger has an optional input in the form of an adaptive card. Use an adaptive card to construct a form to collect information from the user who triggers the flow. For instance, if the flow creates a task, you can use an adaptive card to collect information like the title of the task and the description.

## Collect information from the user

To collect information from the user by using a form, users can select **Create Adaptive Card** in the trigger.

This displays an inline adaptive card editor, where you can drag card elements to construct your own form.

![Adaptive card form designer.](media/trigger-flow-teams-message/ac-card-designer.png)

Each input within the adaptive card form has an ID. You can use the ID later in the flow through dynamic tokens to reference inputs that a user might have entered as part of running the flow.

### Use the message details within the flow

Several message elements are available as a trigger output for use within the flow. Here's an overview of some of the properties:

- **Message content**: The full HTML content of the Teams message.

- **Plain text message output**: The plain text variation of the Teams message.

- **Link to message**: A direct URL to reference the message.

- **Sender display name, Sender ID**: The details about the user who sent the message.

- **Originating user display name, originating user ID**: The details about the user who invoked the flow.


For more information, go to the [full list of trigger outputs](/connectors/teams/).

## Trigger the flow

You must create these flows within the *default* environment for them to appear in Teams.

If you don't see the flows you create with the **For selected message in Teams** trigger, ask your admin to confirm whether the Power Automate Actions app is enabled in the Teams admin center https://admin.teams.microsoft.com/policies/manage-apps. 

Any flow that uses the **For a selected message** trigger shows up as a message action in the Teams message in the **More actions** menu for the flow.<!--note from editor: I assume Joni Sherman, Isaiah Langer, and Megan Bowen are names from sample data?-->

![Trigger from Teams.](media/trigger-flow-teams-message/more-actions-menu.png)

>[!IMPORTANT]
>The name of the flow is used to reference the flow within Teams, so be sure to provide a descriptive name for it.

## Best practices

Be sure to include a form of a confirmation to the user after the flow is completed. We recommend using **Post a message as the flow bot to a user** or **Post a message as the flow bot to a channel** to notify the user in Teams when a triggered flow has been completed.

Here's an example of a cloud flow that creates a work item in Azure DevOps and then posts a confirmation to the originating user.

![Create a task flow.](media/trigger-flow-teams-message/complete-flow.png)

## Known issues and limitations

- You must create these flows within the default environment to ensure they get listed in Teams.

- Only the flow author can trigger the flow. The flow will only be available to other members of the channel/chat if the author explicitly shares it with them.

[!INCLUDE[footer-include](includes/footer-banner.md)]
