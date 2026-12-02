---
title: Create a cloud flow in Power Automate
description: Learn how to create a cloud flow that automatically performs one or more actions when an event occurs.
suite: flow
author: kisubedi
contributors:
  - kewaiss
  - kisubedi
  - v-aangie
  - cyrilanderson
ms.service: power-automate
ms.subservice: cloud-flow
ms.topic: how-to
ms.date: 09/16/2026
ms.update-cycle: 180-days
ms.author: matow
ms.reviewer: cyanderson
search.audienceType: 
  - flowmaker
  - enduser
ms.collection:
  - get-started
ms.custom:
  - sfi-image-nochange
---

# Create a cloud flow in Power Automate

Create a cloud flow that automatically performs one or more tasks when an event triggers it. For example, create a cloud flow that notifies you by email when someone sends a tweet that contains a keyword you specify. In this example, sending a tweet is the event, and sending mail is the action.

## Prerequisites

- An account for [Power Automate](https://make.powerautomate.com)
- An X account
- Office 365 credentials

## Create a cloud flow

1. Sign in to [Power Automate](https://make.powerautomate.com).
1. From the navigation bar on the left, select **My flows**. The **Flows** pane opens. By default, the **Flows** pane is configured to create cloud flows.
1. Select **Create from blank**. A blank flow is created in the flow designer. A single node, **Add a trigger**, appears on the canvas.
1. If you want, select a name for your flow.

    If you skip this step, Power Automate generates a name for you.

1. Select the **Add a trigger** node. The **Add a trigger** pane opens.
1. In the search field, enter **X**.
1. Select **When a new tweet is posted - X**.

    :::image type="content" source="./media/get-started-logic-flow/name-search-trigger-classic-designer.png" alt-text="Screenshot of name your flow and search for the Twitter trigger.":::

1. Set up authentication settings so that your flow can sign in and create a connection to X and listen for the trigger.

   > [!TIP]
   > Connectors support multiple types of authentication. For example, SQL Server supports Microsoft Entra ID, SQL Server authentication, Windows authentication, and SQL connection string. Choose which type of authentication you want to use when configuring a connector.

1. At the bottom of the screen, select **Sign in**. The connection is created and there is a **When a new tweet is posted** node on the designer canvas.

1. In the trigger's **Search text** field, enter **Contoso Company**. The flow runs when a new tweet contains this phrase.

1. Go to [Configure your cloud flow in the designer](#configure-your-cloud-flow-in-the-designer).

## Configure your cloud flow in the designer

[!INCLUDE[designer-tab-experience](./includes/designer-tab-experience.md)]

# [New designer](#tab/new-designer)

1. Ensure you completed the steps in [Create a cloud flow](#create-a-cloud-flow).
1. Select the plus sign (**+**) located after the **When a new tweet is posted** trigger.
1. Enter **send email** in the **Search for an action or connector** field.
1. Under **Office 365 Outlook**, select **Send an email (V2)**. The configuration pane opens.
1. Enter your email address in the **To** field of the configuration pane.
1. Enter **New tweet from:** and add a space in the **Subject** field.
1. Select the lightning bolt to the right and select **Tweeted by** to add a placeholder for it.

    If you don't see the **Tweeted by** dynamic content, select **See more** at the top of the list.

    :::image type="content" source="./media/get-started-logic-flow/add-parameter-new-designer.png" alt-text="Screenshot of adding the Tweeted by dynamic content in the new designer.":::

1. Select the **Body** field, select the lightning bolt, and then select **Tweet text** to add a placeholder for it.

    > [!NOTE]
    > Optionally, add more dynamic content, other text, or both to the body of the email.

1. Close the configuration pane by selecting **<<** in the upper-right corner of the pane.
1. Select **Save** and go to [Test your flow](#test-your-flow).

# [Classic designer](#tab/classic-designer)

1. Ensure you completed the steps in [Create a cloud flow](#create-a-cloud-flow).
1. Select **+ New step**.
1. In the **Choose an operation** field, enter **send email**.
1. In the **Actions** list, select **Send an email (V2) - Office 365 Outlook**.
1. In the **To** field, enter your email address.
1. Enter **New tweet from:** and add a space in the **Subject** field.
1. In the **Dynamic content** list, select **Tweeted by** to add a placeholder for it.

    :::image type="content" source="./media/get-started-logic-flow/add-parameter-classic-designer.png" alt-text="Screenshot of adding the Tweeted by dynamic content.":::

1. Select the **Body** field, and then select **Tweet text** in the **Dynamic content** list to add a placeholder for it.

    > [!NOTE]
    > Optionally, add more dynamic content, other text, or both to the body of the email.

1. Select **Save** and go to [Test your flow](#test-your-flow).

---

## Test your flow

After you [create a cloud flow](#create-a-cloud-flow) and save it, send a tweet with the keyword that you indicated, or wait for someone else to post such a tweet.

In about a minute after the tweet is posted, an email message notifies you of the new tweet.

> [!TIP]
> Use the **Send email (V2)** action to format email in which you customize the font, use bold, italic, or underline, customize the color and highlight, create lists or links, and more.

## Manage a cloud flow

You can have up to 600 flows in your account. If you already have 600 flows, delete one before you create another flow.

1. Sign in to [Power Automate](https://make.powerautomate.com).

1. On the navigation pane to the left, select **My flows**.

1. Select the vertical ellipsis (**&vellip;**) next to the flow you want to manage, and then do any of the following:

   - To pause a cloud flow, select **Turn off**.

        :::image type="content" source="./media/get-started-logic-flow/pause-flow.png" alt-text="Screenshot of pausing a flow.":::

   - To resume a cloud flow, select **Turn on**.

   - To edit a cloud flow, select **Edit** (or the pencil icon) that corresponds to the flow you want to edit.

   - To delete a cloud flow, select **Delete**, and then select **Delete** on the message box that appears.

   - To view the run history of a cloud flow, select the flow from the **My flows** page. Then, select **Details** to see the history under the **28 day run history** section. Select a cloud flow run from the list to view the inputs and outputs of each step.

## Related information

- [Add steps](multi-step-logic-flow.md), such as different ways to be notified, to your flow.
- [Run tasks on a schedule](run-scheduled-tasks.md), when you want an action to occur daily, on a specific date, or after a specific number of minutes.
- [Add a cloud flow to an app](/power-apps/maker/canvas-apps/using-logic-flows)
- [Get started with team flows](create-team-flows.md) and invite others to collaborate with you to design flows.
- [Training: Get started with Power Automate (module)](/training/modules/get-started-flows/)
- [Training: Enhance communication using Power Automate and the Office 365 Users Connector (module)](/training/modules/enhance-communication/)

[!INCLUDE[footer-include](includes/footer-banner.md)]
