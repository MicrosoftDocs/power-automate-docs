A common use of **Power Automate** is to get a **notification** when something happens. Notifications can be **emails**, **text messages**, or **Teams messages**.

## Prerequisites

To send a Teams message to yourself, you need a Microsoft Teams account and a connection to Microsoft Teams in Power Automate.

## Creating flows that send notifications
At the [Power Automate portal](https://make.powerautomate.com), create or edit a cloud flow with the trigger you want to use, then add a Teams action:

1. Add a new action after the trigger.
1. Search for **Teams**, and then select **Post a message to myself** under the **Microsoft Teams** connector.
1. If prompted, sign in with the Teams account where you want to receive the message.
1. In the **Content** field, enter your message. You can include **dynamic content** from the trigger or earlier actions.
1. Save your flow and trigger it to test that the message appears in your own chat in Teams.

## Next lesson
Now that you've seen how to **receive notifications**, let's look at using Power Automate to **copy files**.

