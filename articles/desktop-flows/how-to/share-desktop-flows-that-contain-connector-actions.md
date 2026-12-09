---
title: Share desktop flows that contain connector actions
description: Learn how to share desktop flows that contain connector actions.
author: jpapadimitriou
ms.service: power-automate
ms.subservice: desktop-flow
ms.topic: reference
ms.date: 12/04/2026
ms.author: iomavrid
ms.reviewer: smurkute
contributors:
- jpapadimitriou
- DanaMartens
- yiannismavridis
- k-voulgaris
search.audienceType: 
  - flowmaker
  - enduser
ms.custom: sfi-image-nochange
---

# Share desktop flows that contain connector actions

Sharing a desktop flow that uses connectors follows the same principles as any other desktop flow. However, you need to take a few extra steps because of the connection references in the desktop flows.

> [!NOTE]
> Connectors require [connections](../../add-manage-connections.md). In Power Automate, a connection is the authenticated link between Power Automate and an external service. This connection lets Power Automate access and perform actions on data from various services, such as Office 365, SharePoint, SQL Server, and many others. Each connection is specific to a user and requires authentication to ensure secure access to data and services. Typically, the external service uses OAuth, API keys, or other authentication methods to authenticate the user.

> [!IMPORTANT]
> Sharing a desktop flow doesn't automatically provide access to the underlying connections it uses.

You can share a desktop flow that uses connections with:

- users (run-only level access)
- co-owners

## Run a shared desktop flow that contains connector actions as a user

Makers with user access on a shared desktop flow must bring their own connections when they run the flow. They can only perform attended console-initiated runs.

When you run a shared desktop flow that contains connector actions through the console, a prompt appears for you to provide a valid connection to use. If there's only one available valid connection per connector (or more connections corresponding to the same email account), the prompt is suppressed and doesn't appear.

:::image type="content" source="media/share-desktop-flows-that-contain-connector-actions/bring-your-own-connection.png" alt-text="Screenshot of the dialog for you to add a connection." border="false":::

If compatible existing connections are available, the first one is selected by default.

## Run a shared desktop flow that contains connector actions as a co-owner

Co-owners can modify shared desktop flows and run them. Co-owners can *embed* the connection references (and as a result their underlying connections) to the desktop flows they have access to. By embedding a connection reference to a desktop flow, you allow other co-owners to access the underlying data it provides, for both modifying and running the desktop flow.

> [!NOTE]
> You can only embed or remove connection references from a desktop flow if you own the underlying connection. Other co-owners can only manage connection references they added.

> [!IMPORTANT]
> Embedded connection references are only available to other co-owners in the scope of the shared desktop flow.

### Cloud-initiated runs

To successfully invoke a desktop flow that contains connector actions from a cloud flow, the desktop flow must meet the following requirements:

- The desktop flow uses the [Power Automate v2 schema](../schema.md).
- If you're a co-owner of the flow, all connection references are marked as embedded, unless the cloud flow uses a desktop flow connection with an explicit run owner. Learn more in [Cloud-initiated runs with an explicit run owner](#cloud-initiated-runs-with-an-explicit-run-owner).

To embed a connection reference to a flow that you have access to as a co-owner:

1. Select the desktop flow in [Power Automate](https://make.powerautomate.com) and then select **Details**.
1. In the **Connection references** section, select **Manage**.

    :::image type="content" source="media/share-desktop-flows-that-contain-connector-actions/manage_connection_references_button.png" alt-text="Screenshot of the Manage Connections button." border="false":::

    In the **Connection references** screen, you see all of the connection references used in a flow.
1. Set the **Embedded in desktop flow** option to **Yes** to enable it.

    :::image type="content" source="media/share-desktop-flows-that-contain-connector-actions/embed_a_connection_reference_to_a_flow.png" alt-text="Screenshot of the Manage Connections menu." border="false":::

1. After you confirm your selection, the connection reference is embedded in the desktop flow.

#### Cloud-initiated runs with an explicit run owner

If the cloud flow uses a desktop flow connection with an [explicit run owner](set-runowner-desktopflowconnection.md), such as a service principal, the desktop flow can also use connection references that aren't embedded. The run owner must have access to each non-embedded connection that the desktop flow uses.

#### Known limitations

##### Required connection references not automatically included when importing desktop flows

When you import a desktop flow with embedded connection references in a solution, the required connection references don't automatically include. To work around this limitation, explicitly include the required connection references in the solution alongside the desktop flow.

##### Embedded connection references removed during solution import

Embedded connection references stay embedded only when a user who owns all the embedded connections imports the solution manually. If you import through a pipeline, or the importing user doesn't own all the connections, the connection owner must [embed them again](#run-a-shared-desktop-flow-that-contains-connector-actions-as-a-co-owner) after the import.

### Console runs

Similar to the user use case, when you run a shared desktop flow with connector actions through the console, a prompt appears for you to provide a valid connection to use. If there's only one available valid connection per connector (or more connections corresponding to the same email account), this prompt is suppressed and doesn't appear.
