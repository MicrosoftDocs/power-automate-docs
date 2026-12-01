---
title: Add a condition to a cloud flow in Power Automate
description: Specify that a cloud flow performs one or more tasks only if a condition is true.
services: ''
suite: flow
documentationcenter: na
author: v-aangie
tags: ''
ms.service: power-automate
ms.subservice: cloud-flow
ms.topic: how-to
ms.tgt_pltfrm: na
ms.workload: na
ms.date: 11/26/2026
ms.author: angieandrews
ms.reviewer: cyanderson
search.audienceType: 
  - flowmaker
  - enduser
---

# Add a condition to a cloud flow

Use a **Condition** action to run different actions depending on whether
a comparison is true or false.

In this example, the flow sends an email when a numeric quantity is
greater than or equal to 10.

## Prerequisites

- An existing cloud flow with a trigger and an earlier step that provides
  a nonblank numeric value. This example calls that value **Quantity**;
  use the corresponding numeric value from your flow.
- A connection for the email action you choose to use.

## Add a condition

1. Sign in to [Power Automate](https://make.powerautomate.com),
   open **My flows**, and edit your flow.
1. In the new designer, select the plus (+) icon after the step that
   provides the numeric value. Search for **Condition** and select it.
1. Select the **Condition** card and open its **Parameters** tab.
1. For the left value, insert the numeric output from the earlier step
   using dynamic content. In this example, select **Quantity**.
1. Select **is greater than or equal to** as the comparison operator.
1. Enter **10** for the right value.
1. In the branch that runs when the condition is true, add an email
   action and configure its connection, recipient, and message.
1. Optionally, add actions to the branch that runs when the condition
   is false.
1. Save your flow.

The condition is true for 10 and larger values, and false for values
below 10.

For more information about configuring cards in the new designer, see
[Explore the cloud flows designer](flows-designer.md).

## Test both branches

1. Test the flow with source data that produces a quantity of **9**.
   Confirm that the condition is false and the email action is skipped.
1. Repeat with a quantity of **10**. Confirm that the condition is true
   and the email action runs.
1. Repeat with a quantity of **11**. Confirm that the condition is true.
1. Review the condition inputs and action results in each run.

Saving a flow doesn't verify its connections or branch behavior.

## Next step

Learn how to [use expressions in conditions](use-expressions-in-conditions.md).

[!INCLUDE[footer-include](includes/footer-banner.md)]
