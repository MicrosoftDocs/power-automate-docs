---
title: Understand flow ownership and access
description: Learn about the different ownership models for Power Automate flows and how to manage access to your cloud flows.
#customer intent: As a Power Automate flow owner, I want to understand the different ownership models for Power Automate flows so that I can maintain stability, security, and compliance.
author: manuelap-msft
ms.service: power-automate
ms.subservice: guidance
ms.topic: best-practice
ms.date: 11/25/2026
ms.author: rachaudh
ms.reviewer: edoyle
contributors:
  - manuelap-msft
search.audienceType:
  - admin
  - flowmaker
ms.custom:
  - ai-gen-docs-bap
  - ai-seo-date: 11/25/2026
ai-usage: ai-assisted
---

# Understand flow ownership and access

Power Automate cloud flows can be owned by a service principal application user or a user account. A service principal is an application identity; an application user represents that identity in a Power Platform environment. Choose an ownership model together with the connections, permissions, and licensing the flow requires.

## Ownership of flows (service principal vs user)

Consider whether a service principal application user or a user account is appropriate for each cloud flow. For prerequisites and licensing considerations, see [Support for service principal owned flows](../../service-principal-support.md).

Service principal ownership can help separate flow ownership from an employee's account lifecycle:

- **Ownership continuity**: The application identity isn't tied to an individual employee account.

- **Permission management**: Assign the application user the permissions required for its tasks, and review those permissions separately from the flow's connections.

- **Deployment automation**: A service principal application user can own flows deployed through development, test, and production pipelines.

Changing the flow owner doesn't remove its connection dependencies. If a connection still uses an employee's account, actions that depend on that connection can fail when the account or connection is no longer available. Review connections during ownership changes and employee departures. See [Manage a shared flow when its creator leaves](../../create-team-flows.md#manage-flows-when-the-user-who-created-a-shared-flow-leaves-the-organization).

Advantages of user account ownership include:

- **Ease of setup**: Users can create and own flows with minimal setup, making it easier for them to develop and manage their own flows.

- **Human interaction**: If the flow involves tasks that require human approval, decision-making, or interaction, a user account might be more appropriate.

- **Personalized context**: Configure the flow's connections for the account and permissions the scenario requires. Ownership alone doesn't determine the identity used by every connector operation.

### Ownership best practices

For critical or long-running flows, consider using a service principal application user to separate ownership from individual employee accounts. Validate the connection, permission, and licensing requirements before changing ownership; service principal ownership alone doesn't guarantee uninterrupted operation.

For user-specific or interactive flows, use a user account when the flow needs the specific context of a user or involves user interaction.

## Co-ownership of flows

To share a cloud flow, add a co-owner. Co-owners of a cloud flow can perform the following actions:

- View the flow run history.
- Manage the properties of the flow; for example, start or stop the flow, add owners, or update credentials for a connection.
- Edit the flow; for example, add or remove an action or condition.
- Add or remove other owners, including guest users, but not the flow's creator.
- Delete the flow.

Only add co-owners as needed for flow collaboration. In most cases, if a flow needs to be shared, share it with run-only permissions, which restrict users from viewing the flow run history or making any changes. Sharing a flow also lets the owner specify whether it uses the connections of the user who invokes the flow or the built-in connections of the user or account that created the flow.

Run-only sharing applies to supported instant flows. Review whether each connection is embedded or **Provided by run-only user** before sharing. Co-owners can change which connections a flow uses, but they can't modify credentials for a connection another owner created.

:::image type="content" source="media/run-only-users.png" alt-text="Screenshot of a flow in Power Automate that was shared with run-only permissions." lightbox="media/run-only-users.png":::

Learn more in [Share a cloud flow](/power-automate/create-team-flows).

## Use security roles for appropriate access

Administrative access to an environment and access to Dataverse data aren't interchangeable. The Environment Admin role applies to environments without a Dataverse database. In environments with Dataverse, security roles and table privileges determine data access; the System Administrator role provides full administrative access in that environment.

Don't assume that a tenant-level administrative role automatically grants Dataverse data access. Review the user's roles and the privileges needed for the specific task. See [Role-based security roles for Dataverse](/power-platform/admin/database-security).
