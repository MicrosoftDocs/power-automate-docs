---
title: Common ways to use a form in a flow
description: Learn some of the most popular ways to use a form in an automated flow.
suite: flow
author: radioblazer
ms.topic: article
ms.date: 09/21/2026
ms.update-cycle: 180-days
ms.author: matow
ms.reviewer: cyanderson
ms.collection: bap-ai-copilot
search.audienceType: 
  - flowmaker
  - enduser
ms.custom: sfi-image-nochange
---

# Common ways to use a form in a flow

If you're not sure where to start, these are some of the most common ways people use Microsoft Forms with Power Automate:

- Send an email when there's a new form response
- Send an email to the form responder
- Send an approval request with the form details
- Add form responses to an Excel worksheet
- Get an attachment from a form and send it in an email

## Send an email when there's a new form response

Turn on email notifications for the form's owners in your form settings. If you want someone else to be notified when a response is submitted, create a custom email notification with Power Automate.

[!INCLUDE[designer-tab-experience](../includes/designer-tab-experience.md)]

# [New designer](#tab/new-designer)

1. Sign in to [Power Automate](https://make.powerautomate.com), then select **Create** > **Automated cloud flow**.
1. Enter a flow name and select the Microsoft Forms **When a new response is submitted** trigger, then select **Create**.
1. On the trigger's **Parameters** tab, select your form in **Form Id**. If prompted, sign in to Microsoft Forms.
1. Below the trigger, select the plus sign (**+**) and add the Microsoft Forms **Get response details** action.
1. Set **Form Id** to the same form, and set **Response Id** to the **Response Id** dynamic content from the trigger.
1. Add the Office 365 Outlook **Send an email (V2)** action. If prompted, sign in to Outlook.
1. Enter the recipients in **To**, and enter a **Subject** and **Body**. Add dynamic content from **Get response details** to include answers from the form.
1. Save the flow, submit a test response to the form, and confirm that the email contains the response details.

# [Classic designer](#tab/classic-designer)

Start with a prebuilt template and customize it to help your managers plan for employees' summer vacations.

1. Search for **Microsoft Forms** in the [Power Automate template gallery](https://make.powerautomate.com/templates/), and then select the template named **Notify me in Outlook when a student completes a quiz**.

1. If needed, sign in to the connectors, and then select **Continue**.

1. In the first step in the flow, **When a new response is submitted**, select your form in the **Form Id** box.
1. In the next step in the flow, **Apply to each**, select your form again in the **Form Id** field. Leave everything else as it is.
1. Skip the Office 365 [**Get my profile (V2)**](/connectors/office365/) step.

    If you don't need to send the email to yourself, you can delete this step.

1. In the final step in the flow, [**Send an email**](/connectors/office365/), enter the recipients, subject, and body of the email. Select dynamic content to include details from the form response in your email.

    :::image type="content" source="../media/forms/email-flow-step3.png" alt-text="Screenshot of an Outlook send email action in a flow under construction, with custom information highlighted.":::

1. Select the flow name at the top of the Power Automate canvas and change it as you like.
1. Save and test your flow.

---

## Send an email to the form responder

Turn on email receipts for respondents in your form settings. If you want to customize the email they receive, use Power Automate.

# [New designer](#tab/new-designer)

1. Follow the new designer steps in [Send an email when there's a new form response](#send-an-email-when-theres-a-new-form-response).
1. In the **Send an email (V2)** action, set **To** to the **Responders' Email** dynamic content from **Get response details**.
1. Enter the **Subject** and **Body**, including the form answers from **Get response details**.
1. Save the flow, submit a test response, and confirm that the responder receives the email.

> [!NOTE]
> For anonymous forms, collect an email address in a form question and use that answer instead of **Responders' Email**.

# [Classic designer](#tab/classic-designer)

Follow the steps to [send an email when there's a new form response](#send-an-email-when-theres-a-new-form-response), but send the email to the responder.

:::image type="content" source="../media/forms/responder-email-flow.png" alt-text="Screenshot of an Outlook send email action in a flow under construction, with the responder's email address highlighted.":::

---

## Send an approval request with the form details

In this example, create a vacation approval request. Build the flow in the new designer, or customize a prebuilt template in the classic designer.

# [New designer](#tab/new-designer)

1. Create an automated cloud flow with the Microsoft Forms **When a new response is submitted** trigger and **Get response details** action, following the first five new designer steps in [Send an email when there's a new form response](#send-an-email-when-theres-a-new-form-response).
1. After **Get response details**, add the Approvals **Start and wait for an approval** action.
1. Set **Approval type** to **Approve/Reject - First to respond**, enter a **Title**, and enter the approver's email address in **Assigned to**.
1. In **Details**, add the form answers from **Get response details**.
1. Add a **Condition** action after the approval. Compare the approval's **Outcome** dynamic content with **Approve** using **is equal to**.
1. In the **True** branch, add Office 365 Outlook **Send an email (V2)**. Set **To** to **Responders' Email** from **Get response details**, and enter a subject and body confirming the approval.
1. In the **False** branch, add another **Send an email (V2)** action addressed to the responder, with a subject and body explaining that the request was rejected.
1. Save and test the flow by submitting a form response. Test both approval and rejection, and verify the email sent to the responder.

# [Classic designer](#tab/classic-designer)

1. Search for **Microsoft Forms** in the [Power Automate template gallery](https://make.powerautomate.com/templates/) and select the template named **Send form responses for approval**.

1. Sign in to or create the connectors, as needed, and select **Continue**.

1. In the first step in the flow, "When a new response is submitted," select your form in the **Form Id** box.

1. In the next step in the flow, **Apply to each**, select your form again in the **Form Id** box. Leave everything else as it is.

1. In the next step in the flow, "[Start and wait for an approval](/power-automate/modern-approvals#add-an-approval-action.md)," select the **Approval type**, enter a **Title**, and enter the approvers' email addresses in **Assigned to**. Select dynamic content to include details from the form response in the approval request.

    :::image type="content" source="../media/forms/approval-flow-step3.png" alt-text="Screenshot of an approval action in a flow under construction, with custom information highlighted.":::

1. Skip the **Condition** action.

1. In the **If yes** step:

    - Delete the SharePoint action that comes with the template.
    - Add an Office 365 Outlook **Send an email (V2)** action.
    - In the **To** box, select the dynamic content **Responders' Email**.
    - Enter the subject and body of the email.

1. In the **If no** step:

    - Delete the Office 365 "Get my profile (V2)" step that comes with the template.
    - In the "Send an email (V2)" action, in the **To** box, select the dynamic content **Responders' Email**.
    - Enter the subject and body of the email.

1. At the top of the Power Automate canvas, select the flow name and change it as you like.

1. Save and test your flow.

For more examples of approval flows, go to [Manage sequential approvals](../sequential-modern-approvals.md).

---

## Add form responses to an Excel worksheet

In this example, you create a flow from blank. Continuing with the scenario from our earlier examples, use the flow to record employees' names and vacation dates in an Excel table when they submit their summer vacation form.

# [New designer](#tab/new-designer)

1. Create an Excel workbook stored in OneDrive for Business or SharePoint. Add a table with columns for the employee's name, vacation start date, and return date. Save and close the workbook.
1. Create an automated cloud flow with the Microsoft Forms **When a new response is submitted** trigger and **Get response details** action, following the first five new designer steps in [Send an email when there's a new form response](#send-an-email-when-theres-a-new-form-response).
1. Add the Office 365 Users **Get user profile (V2)** action. Set **User (UPN)** to **Responders' Email** from **Get response details**.
1. Add the Excel Online (Business) **Add a row into a table** action.
1. Select the **Location**, **Document Library**, **File**, and **Table** for your workbook.
1. Map the name column to **Display Name** from **Get user profile (V2)**. Map the vacation date columns to the corresponding answers from **Get response details**.
1. Save the flow, submit a test form response, and confirm that a row is added to the table.

To record only approved requests, add the Excel action in the **True** branch of the approval condition described in [Send an approval request with the form details](#send-an-approval-request-with-the-form-details).

# [Classic designer](#tab/classic-designer)

1. Create a workbook in Excel Online. Add a table with one column for each question on your form. Save and close the workbook.
1. In Power Automate, create an automated cloud flow from blank. Select the Microsoft Forms **When a new response is submitted** trigger.
1. In the first step in the flow, **When a new response is submitted**, select your form in the **Form Id** box.
1. Add this step to your flow:

    - Search for **forms** and select **Microsoft Forms**.
    - Select **Get response details**.
    - Select your form in the **Form Id** box.

1. Add this step to your flow:

    - Search for **profile** and select **Office 365 Users**.
    - Select **Get user profile (V2)**.
    - In the **User (UPN)** box, select the dynamic content **Responders' Email**. This action looks up the responder's name by the email address on the form.

1. Add this step to your flow:

    - Search for **excel** and select **Excel Online (Business)**.
    - Select **Add a row into a table**.
    - Select the **Location** and **Document Library**.
    - Select the folder icon and browse to the Excel workbook you created earlier.
    - Select the **Table**.
    - In each column in the table, select the corresponding dynamic content.

1. Select the flow name at the top of the Power Automate canvas and change it as you like.
1. Save and test your flow.

    :::image type="content" source="../media/forms/excel-flow-table-after.png" alt-text="Screenshot of an Excel table with Name, Vacation Start, and Return columns filled with form data.":::

You can use a template to [add an approval step before a form response is added to the Excel table](https://make.powerautomate.com/galleries/public/templates/66f56b919fd64aeabec37245ed927c47/approve-a-microsoft-forms-response-to-add-a-row-to-an-excel-spreadsheet/).

---

## Get an attachment from a form and send it in an email

In this example, you create a flow from blank. Use the flow to create a share link for a file that's uploaded on your summer vacation form, and then email the link.

:::image type="content" source="../media/forms/attachment-flow-form-upload.png" alt-text="Screenshot of a file upload option on a form.":::

### Select your form

1. In Power Automate, create an automated cloud flow from blank.
1. Select the Microsoft Forms **When a new response is submitted** trigger.
1. In the first step in the flow, **When a new response is submitted**, select your form in the **Form Id** box.
1. Add a step to your flow:

    - Search for **forms**, and then select **Microsoft Forms**.
    - Select **Get response details**.
    - Select your form in the **Form Id** box.

## Use a JSON schema to find the uploaded file

1. Save and test your flow. Be sure to upload a file to your form.

    This step allows Power Automate to use the test run to generate a sample JSON schema for the uploaded file.

1. On your flow's information page, under **28-day run history**, select the test run.

    :::image type="content" source="../media/forms/attachment-flow-run-history.png" alt-text="Screenshot of a flow's run history with a test run highlighted.":::

1. Expand the **Get response details** step and copy the contents of the file upload output.

    :::image type="content" source="../media/forms/attachment-flow-run-outputs.png" alt-text="Screenshot of a flow's form inputs and outputs, with the file upload output highlighted.":::

1. In the upper-right corner of the window, select the **Edit** pencil icon to open the flow canvas.

1. Add a step to your flow:

    - Search for "parse" and select **Parse JSON**.
    - In the **Content** box, select the dynamic content that corresponds to the file upload option on the form.

        :::image type="content" source="../media/forms/attachment-flow-step2.png" alt-text="Screenshot of a Data Operation Parse JSON action in a flow under construction, with the form's file upload dynamic content highlighted.":::

1. Select **Generate from sample**.

1. Under **Insert a sample JSON payload**, select the box and paste the file upload output you copied earlier, and then select **Done**.

    :::image type="content" source="../media/forms/attachment-flow-sample-payload.png" alt-text="Screenshot of a sample JSON payload.":::

    The **Parse JSON** action should look something like this after you select **Done**:

    :::image type="content" source="../media/forms/attachment-flow-json-schema.png" alt-text="Screenshot of the Parse JSON action with a JSON schema.":::

## Create a share link and email the URL

1. Add a step to your flow:

    - Search for "create share link" and select the OneDrive for Business action **Create share link**.
    - Select the **File** box. The dynamic content panel opens. Select the **Expression** tab.
    - Type the following expression: **first(body('Parse_JSON'))?['id']**
    - Select the **Link type** and **Link scope**.
    - Select **OK**.

        :::image type="content" source="../media/forms/attachment-flow-share-link-step.png" alt-text="Screenshot of a OneDrive Create share link action in a flow under construction, with the form's uploaded file, link type, and link scope highlighted.":::

1. Add a step to your flow:

    - Search for "send email" and select the Office 365 Outlook action **Send an email (V2)**.
    - Enter the recipients, subject, and body of the email. Select dynamic content to include details from the form response in your email.

        :::image type="content" source="../media/forms/attachment-flow-share-link-step-final.png" alt-text="Screenshot of an Outlook send email action in a flow under construction, with custom information and dynamic content highlighted.":::

## Convert the URL to a clickable link

To make the URL of the shared file a clickable link in the email, use the HTML editor and an anchor tag:

1. In the email body toolbar, select the **HTML view** icon (**</>**).
1. Enclose the dynamic content **Web URL** and **name** in an anchor tag to turn them into a link and the link title, respectively.

In this example, you enter the following HTML in the email body, where text in curly brackets indicates the dynamic content:

```html
<a href="{WebURL}">{name}</a>
```

The following example shows how to specify a different owner:

:::image type="content" source="../media/forms/attachment-flow-share-link-step-final2.png" alt-text="Screenshot of an Outlook send email action in a flow under construction, with custom information and dynamic content highlighted in HTML view.":::

 You can combine [getting an attachment from a form and creating an approval flow](../approval-attachments.md).


[!INCLUDE[footer-include](../includes/footer-banner.md)]
