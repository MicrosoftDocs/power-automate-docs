---
title: Run a cloud flow on a schedule in Power Automate
description: Learn how to automate recurring tasks by running a cloud flow on a schedule, such as every day or every hour.
suite: flow
author: kewaiss
contributors:
  - puneet-singh1
  - kisubedi
  - kartikraop
  - v-aangie
  - cyrilanderson
ms.author: matow
ms.reviewer: cyanderson
ms.service: power-automate
ms.subservice: cloud-flow
ms.topic: how-to
ms.date: 09/16/2026
ms.update-cycle: 180-days
search.audienceType: 
  - flowmaker
  - enduser
---
# Run a cloud flow on a schedule

Create a cloud flow that performs one or more tasks such as sending a report in email.

- Once a day, an hour, or a minute.
- On a date that you specify.
- After many days, hours, or minutes that you specify.

## Create a scheduled cloud flow

Create a scheduled cloud flow from blank, then configure its **Recurrence** trigger and actions in the designer.

1. Sign in to [Power Automate](https://make.powerautomate.com).
1. Select **My flows** and then select the **Cloud flows** tab if not already selected.
1. Select **Create from blank**. A new blank flow is created in the designer, with a single **Add a trigger** node.
1. Select the **Add a trigger** node. The **Add a trigger** pane opens.
1. In the search field, enter **Recurrence**.
1. Select **Recurrence**. The **Add a trigger** node is replaced with a **Recurrence** trigger in the designer and the **Recurrence** editor opens so that you can set up the recurrence.
1. Enter the **Interval** and **Frequency** for the recurrence. For example to run the flow once a week, use **Interval = 1** and **Frequency = Week**.
1. Under **Start time**, enter the start date and time in the format: YYYY-MM-DDTHH:MM:SSZ.
1. Select **Create**.

    :::image type="content" source="media/run-scheduled-tasks/select-recurrence-aa.png" alt-text="Screenshot of the options to set up a scheduled flow.":::

1. Go to [Configure cloud flow triggers and actions](#configure-cloud-flow-triggers-and-actions).

## Configure cloud flow triggers and actions

[!INCLUDE[designer-tab-experience](./includes/designer-tab-experience.md)]

1. Ensure you [created a scheduled cloud flow](#create-a-scheduled-cloud-flow).
1. Select the trigger or action to configure.
1. Configure the parameters.
    - New designer: In the designer, select the trigger or action. The configuration pane opens on the left side of the screen.
    - Classic designer: In the designer, select **Recurrence** > **Show advanced options**. When you select **Show advanced options**, the dropdown name changes to **Hide advanced options**.

    |New designer  |Classic designer  |
    |---------|---------|
    |:::image type="content" source="./media/run-scheduled-tasks/select-recurrence-new.png" alt-text="Screenshot of a prompt to create a scheduled flow in the action configuration pane.":::    | :::image type="content" source="./media/run-scheduled-tasks/select-recurrence1.png" alt-text="Screenshot of show/hide advanced options.":::        |

1. In the **Time zone** field, select a time zone from the dropdown list to specify whether the **Start time** reflects a local time zone, Coordinated Universal Time (UTC), or other time zone.
1. In the **Start time** field, enter a start time in this format: YYYY-MM-DDTHH:MM:SSZ.
    - YYYY = four-digit year
    - MM = two-digit month (01-12)
    - DD = two-digit day of the month (01-31)
    - T = literal character that separates the date and time
    - HH = two-digit hour in 24-hour format (00-23)
    - MM = two-digit minute (00-59)
    - SS = two-digit second (00-59)
    - Z = literal character that indicates UTC time

    For example, enter **2025-03-24T22:00:00Z** to specify 3:00 PM Pacific time on March 24, 2025.
1. If you specified **Day** under **Frequency**, select the time of day when the flow should run in the **At these hours** and **At these minutes** dropdown lists.
1. If you specified **Week** under **Frequency**, do the following:

    - In the **On these days** and **At these hours** dropdown menus, select the day or days of the week on which the flow should run and the time or times of day when the flow should run.
    - In the **At these minutes** field, enter the minute values (from 0 to 59) separated by a comma.

    If you run a flow on the month frequency, the flow runs on the same date each month.

1. Add the action or actions that you want the flow to take, as described in [Create a cloud flow from scratch](get-started-logic-flow.md).

### Example: Send a reminder every Monday

To send a weekly email reminder starting next week, configure the flow as follows. You need an Office 365 Outlook account and a connection to Office 365 Outlook.

1. On the **Recurrence** trigger, set **Interval** to **1** and **Frequency** to **Week**.
1. Select your **Time zone** and set **Start time** to next Monday at the time you want the reminder to begin.
1. Set **On these days** to **Monday** and choose the hours and minutes when the flow should run.
1. Below the trigger, add the Office 365 Outlook **Send an email (V2)** action. If prompted, sign in to create the connection.
1. Set **To** to the recipient's email address, **Subject** to **MPR document reminder**, and **Body** to **Your MPR document is due.**
1. Select **Save**, then [test your flow](get-started-with-cloud-flows.md#test-your-cloud-flow).

To change the reminder to every two weeks, edit the **Recurrence** trigger and set **Interval** to **2**. Save the flow after changing the schedule.

## Related information

[Advanced options in Azure Logic Apps](/azure/connectors/connectors-native-recurrence)

[!INCLUDE[footer-include](includes/footer-banner.md)]
