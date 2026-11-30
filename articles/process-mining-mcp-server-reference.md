---
title: Process Mining Model Context Protocol (MCP) server reference
description: Technical reference for the Process Mining Model Context Protocol (MCP) server tools, request/response structures, and filtering capabilities.
author: praak
contributors:
  - v-aangie
  - cyrilanderson
ms.service: power-automate
ms.subservice: process-advisor
ms.topic: reference
ms.date: 11/30/2026
ms.author: praak
ms.reviewer: cyanderson
search.audienceType:
  - processanalyst
  - flowmaker
  - enduser
---

# Process Mining Model Context Protocol (MCP) server reference

Bring process intelligence into everyday business conversations with the Power Automate Process Mining MCP server. Move from a performance question to supporting cases, meaningful comparisons, and a clearer next step through an agent connected to your process data.

Model Context Protocol, or MCP, connects your agent to Process Mining. You describe what you want to understand, and the agent uses the available tools to retrieve the relevant data. You don't need to write code or provide technical identifiers to start a conversation.

## Put process intelligence to work in the agentic era

Process intelligence becomes more useful when you connect an observation with the evidence behind it. MCP brings process discovery, analysis, filtering, calculations, and supported saved changes into one conversational workflow. Your question guides the investigation instead of requiring you to coordinate every analytical step yourself.

This is an agentic approach to process mining: the agent selects supported tools as the investigation develops, while you guide the business purpose. Start with an overall picture, explore a department or path through the process, and examine the cases behind a pattern. Each follow-up connects another part of the evidence.

The value extends beyond getting an answer. Business users gain a way to explore process data in their own words, analysts gain a conversational route through related analyses, and process owners gain supported ways to turn a reviewed finding into a saved view or measure. Together, these capabilities make process intelligence part of the discussion about what to investigate and improve.

This is a significant step forward in how people engage with process mining. The business question drives a connected investigation, with process evidence behind the conversation and people in control of the decisions. MCP provides the connection that brings those analytical capabilities into agent-led work.

## Before you start

You need an active Process Mining license, access to a process with imported data, and an agent connected to Process Mining. Ask your agent maker or administrator for help if you don't have a connected agent.

The features available to you depend on the agent's setup, your process access, and the capabilities enabled in your environment. Preparing or saving configuration changes also requires owner or co-owner access to the process.

## Start with the process you want to understand

Begin by asking which processes are available. Choose one from the answer instead of assuming that the agent knows which process you mean.

For example, enter:

`Which processes are available to me?`

Then ask:

`Use the Contoso order process. Explain what data is available for analysis.`

The agent checks the process data before choosing an analysis. If you want to use a saved view, ask the agent to list the views and confirm your choice. A saved view may contain filters that change which cases appear in the answer.

Contoso and the other names in these examples are fictitious. Use the names returned for your own process.

## Find where work takes longer

Start with a broad question, such as:

`Summarize performance for this process.`

Use the summary to choose a follow-up question:

`Which three activities have the longest average duration?`

The agent retrieves the available performance measures and identifies the activities that match your request. Use that evidence to focus the investigation and choose which cases or process paths deserve a closer look.

Ask the agent to explain the measure and its units if the answer is unclear. It should use only the measures returned for your process, not add unsupported figures such as a median or a service-level compliance rate.

## Explore cases and different paths through the process

A case is one instance of a process, such as a single order. A variant is a distinct sequence of activities followed by cases.

Ask about cases when you need examples to investigate:

`Show cases that took longer than five days.`

Ask about variants when you want to compare how work flows:

`Compare the most frequent variants and their average case duration.`

To examine how work moves between steps, ask about transitions:

`Show the transitions between activities and their duration metrics.`

Check whether the agent returned all matching results or only a selection.
A short list of cases doesn't necessarily represent the entire process.

## Compare departments, periods, and other groups

Narrow a question to the part of the business that matters:

`Show the same analysis for the Sales department.`

The agent first needs to find a suitable attribute and its actual values. An attribute is a property recorded in the process data, such as Department or Customer. Your process may use different names or may not contain that information.

Filters apply to the current analysis without changing a saved view. Keep the same process, measures, and filter scope when comparing results.

To investigate a possible relationship, ask:

`How does Customer relate to case duration?`

This analysis requires an attribute recorded at the case level. A relationship between an attribute and duration doesn't establish the cause of a delay.

## Follow related orders, deliveries, and invoices

Some processes connect several kinds of business objects instead of following only one case type. Object-centric process mining helps you examine those relationships.

For example, an order might relate to deliveries and invoices. Start by asking:

`Which types of business objects are available in this process?`

After selecting an available type, ask about its individual objects or their transitions. For end-to-end analysis, ask about executions anchored on a particular object type:

`Summarize process executions starting from the Order object type.`

A process execution isn't the same as an individual object. Confirm which one the answer describes before comparing counts or durations. Filters that include related objects may also bring additional orders, deliveries, or invoices into the analysis.

## Ask for a calculation that matches your question

If a built-in measure doesn't answer your question, describe the calculation you need:

`Add a calculated measure to this analysis, but don't save a custom metric.`

Explain what the measure should represent and how you want to use it. The agent checks the available formula language and validates the calculation against the selected process before using it.

A temporary calculation belongs to the analysis. It doesn't create a saved metric or change a dashboard. If a required attribute or calculation isn't supported, the agent should explain the limitation instead of inventing a result.

## Turn an insight into a reviewed change

Keep a useful perspective available for the next conversation by preparing a saved view, dashboard tab, or reusable measure. This connects analysis with a practical next step while keeping you in control of what changes.

An ordinary analysis question remains a request for information. For example, asking to compare departments shouldn't create a view or change a dashboard.

If you own or co-own the process and your agent supports saved changes, request the change explicitly. Supported tasks include creating or updating views, dashboard tabs, and reusable calculated metrics.

For example:

`Prepare a new view for the Sales department. Show me the proposed change before saving it.`

The agent should check the existing configuration, explain the proposed change, and ask for your confirmation. Changes to reusable metrics may affect existing views and tabs, so review those effects before approving a save.

For case-based processes, supported agents also help you review or change business rules and simple case categorization. Case categorization identifies start, end, and stuck-case conditions. These capabilities don't apply to object-centric processes in this tool set.

If a save fails or its outcome is unclear, check the saved configuration before trying again. Repeating an uncertain request might create a duplicate or overwrite another person's work.

## Understand the evidence behind an answer

Larger analyses may take longer to finish. Your agent should wait for the result or explain that the analysis isn't complete. An unfinished query isn't evidence that the process has no data.

Some answers include usable measures alongside measures that failed. The agent should identify the missing information and avoid conclusions that depend on it. For example, it shouldn't name the slowest cases if the duration measure failed.

Treat a missing value as unknown, not as zero. Check the process, saved view, filters, and units before comparing the answer with another report.

## Tools available to your agent

Tools are the individual actions your agent brings together behind the scenes. Their value comes from working together: finding the right process, following the evidence, preparing a calculation, or supporting a reviewed change. You don't need to remember their names to ask questions.

Not every environment exposes every tool.

Every tool that saves a change requires explicit confirmation. Access to an analytical tool doesn't grant permission to change configuration.

### Find processes and choose a view

| Tool | Purpose and business value |
|---|---|
| **Find case-based processes**<br>`get_processes` | Start with the case-based processes available to your account in the selected environment. The agent uses this tool to present those choices before beginning an investigation. This gives the conversation a clear business starting point, such as a selected order or purchasing process. |
| **Find object-centric processes**<br>`get_ocpm_processes` | Discover processes that connect several types of business objects, such as orders, deliveries, and invoices. This tool identifies accessible object-centric processes separately from case-based processes. It opens an analysis path for questions that extend beyond a single kind of case. |
| **Choose a saved view**<br>`get_views` | Continue an investigation from a familiar business perspective rather than starting every conversation from scratch. This tool lists the saved views available for the selected process. Confirming a view helps the agent carry its existing filters into the next question. |
| **Find dashboard tabs**<br>`get_tabs` | Connect a requested dashboard change to the part of a view you actually use. When enabled, this tool lists the tabs in a selected view so that you and the agent can identify the intended target. This keeps the conversation focused on the right dashboard content before preparing a change. |
| **Understand the available data**<br>`get_process_details_v2` | Build the analysis around what your process records. This tool describes the selected process or view, including its attributes and existing measures. That context helps the agent translate business terms into relevant questions instead of guessing which data exists. |

### Investigate case-based performance

| Tool | Purpose and business value |
|---|---|
| **Summarize performance**<br>`get_process_overall_metrics_v2` | Establish a shared starting point before exploring a specific concern. This tool retrieves process-level measures, including available counts and time measures. Use the summary to decide whether to investigate particular activities, groups of cases, or paths through the process. |
| **Find slow activities**<br>`get_bottleneck_analysis_v2` | Focus attention on activities with the longest average duration. This tool ranks those activities and gives the agent evidence for a targeted follow-up. It helps turn a broad concern about delays into a more specific investigation of activities and supporting cases. |
| **Compare paths through the process**<br>`get_variants_with_metrics_v2` | Understand how performance differs across variants, the distinct paths followed by cases. This tool retrieves measures such as case counts and average case duration for comparison. This helps you identify which common or longer-running paths deserve more attention. |
| **Examine transitions**<br>`get_edges_with_metrics_v2` | Extend the investigation from individual activities to the movement between them. This tool retrieves transition measures, including available frequency and duration information. These connections add another perspective when discussing where work slows or repeats. |
| **Inspect individual cases**<br>`get_cases_with_metrics_v2` | Move from a process-wide pattern to concrete records for closer review. This tool retrieves individual cases and their measures, such as duration and event count. Use those cases as evidence for a discussion about what happened, rather than relying only on an average. |
| **Find recorded values**<br>`get_attribute_values_v2` | Ground a comparison in the categories that actually appear in your process. This tool retrieves recorded values for a selected attribute, such as Department. This helps the agent prepare a relevant filter and keeps the conversation aligned with your business data. |
| **Compare groups**<br>`get_attribute_statistics` | Explore how performance differs across recorded attribute values. When enabled, this tool provides grouped statistics for case-based analysis, such as duration measures by department. The result supports a comparison between groups without treating a few individual cases as the whole picture. |
| **Explore relationships**<br>`get_correlation_v2` | Develop better questions about possible influences on performance. This tool examines how a case-level attribute relates to a selected measure, such as case duration. Use the relationship to guide further investigation, not as proof that the attribute causes the outcome. |

### Explore related business objects

| Tool | Purpose and business value |
|---|---|
| **Discover object types**<br>`get_ocpm_object_types` | Understand which kinds of business objects an object-centric process connects. This tool returns object types with measures such as object counts and average duration. It gives the agent a grounded starting point for an investigation involving orders, deliveries, invoices, or other objects. |
| **Inspect objects**<br>`get_ocpm_objects` | Bring an object-centric summary down to individual business records. This tool retrieves objects of a selected type and their available measures. Use it to examine the records behind a pattern and decide which object-level questions to explore next. |
| **Examine object transitions**<br>`get_ocpm_edges` | Explore how recorded work moves between activities in an object-centric process. This tool retrieves transitions with their object-type context and performance measures. This adds flow information to the analysis without losing the distinction between different kinds of business objects. |
| **Inspect end-to-end executions**<br>`get_ocpm_process_executions` | Look at end-to-end process executions anchored on a selected object type. This tool retrieves those executions with measures such as duration and object count. It helps you investigate end-to-end runs while keeping them distinct from individual orders, invoices, or other objects. |
| **Summarize executions**<br>`get_ocpm_process_execution_statistics` | Establish a baseline for an object-centric investigation before inspecting individual runs. This tool returns execution counts and average execution duration for the selected leading object type. Use that overview to frame more focused questions about execution performance. |

### Prepare filters and calculations

| Tool | Purpose and business value |
|---|---|
| **Choose an appropriate filter**<br>`get_filter_contract` | Turn a business condition into a supported way to focus the analysis. This tool explains the filters available for the process type and task. It helps the agent distinguish a temporary analytical selection from a change to saved view filters without asking you to construct the filter. |
| **Find calculation guidance**<br>`get_custom_metric_language_reference` | Explore a measure that fits your business question rather than stopping at the standard summary. This tool gives the agent guidance on supported functions and formula language. This provides a foundation for preparing a calculation that matches the available capabilities. |
| **Check a calculation**<br>`validate_custom_metric_formula` | Give a proposed calculation a check against the selected process before using it in an analysis. This tool reports whether the formula is valid and where it is compatible. It helps the agent resolve problems before requesting results; the check itself doesn't execute or save the calculation. |

### Retrieve a longer-running analysis

| Tool | Purpose and business value |
|---|---|
| **Collect the completed result**<br>`get_operation_result` | Keep larger investigations connected to the original analytical request. This tool checks an analysis that is still being prepared and retrieves its result when available. It lets the agent follow that request through to an answer or explain why the result remains incomplete. |

### Prepare a saved change

| Tool | Purpose and business value |
|---|---|
| **Read the current setup**<br>`get_authoring_snapshot` | Prepare a change in the context of what your process already contains. This tool reads the current configuration needed for that proposal. This helps the agent plan a targeted update and explain how it fits the existing views, measures, and selected dashboard content. |
| **Review existing filters**<br>`get_authoring_filters` | Understand which saved conditions already shape a view or tab before changing them. This tool retrieves those filters for review. It helps the agent preserve the intended business scope and adjust only the conditions involved in your request. |
| **Check supported dashboard content**<br>`get_dashboard_authoring_reference` | Connect an idea for a dashboard with the elements supported for your process. This tool describes available dashboard elements and templates. This helps the agent prepare a proposal that fits the selected process rather than suggesting unsupported content. |
| **Check a proposed change**<br>`validate_authoring_change` | Review a better-prepared proposal before deciding to save it. This tool checks supported view, tab, and saved-metric changes without committing them. It highlights issues for the agent to resolve while leaving the decision to save with you. |

### Save views and dashboard tabs

| Tool | Purpose and business value |
|---|---|
| **Create a view**<br>`create_view` | Keep a useful business perspective available beyond the current conversation. This tool saves a new process view with supported initial settings and filters. After your confirmation, it provides a new place to continue the analysis without changing an existing view. |
| **Update a view**<br>`update_view` | Refine an established perspective as your analysis needs develop. This tool changes supported settings or filters in a selected view while preserving omitted settings. Review the proposed scope before confirming so that the update reflects the perspective you intend to keep. |
| **Create a tab**<br>`create_tab` | Give a reviewed analysis a place in a selected process view. This tool adds a dashboard tab using supported dashboard content. This helps you organize measures for continued exploration or discussion with colleagues after confirming the proposed tab. |
| **Update a tab**<br>`update_tab` | Improve an existing dashboard with a focused change rather than replacing its entire content. This tool changes supported elements or filters in the selected tab. It helps you refine the view of a process while keeping unrelated dashboard content intact. |

### Save metrics and case categorization

| Tool | Purpose and business value |
|---|---|
| **Create a reusable measure**<br>`create_custom_metric` | Turn a useful calculation into a measure for recurring business questions. This tool saves a calculated metric after review and confirmation. This moves the definition beyond a one-off analysis and makes it available for supported uses in the process. |
| **Update a reusable measure**<br>`update_custom_metric` | Keep an established measure aligned with the business definition you intend to use. This tool refines a saved metric's name, formula, or availability. Review the effects on dependent views and tabs before confirming a change to a measure used elsewhere. |
| **Update case categorization**<br>`update_case_categorization` | Align supported case categories with how you interpret the process. This tool changes simple start, end, and stuck-case settings for case-based processes. It supports a reviewed adjustment to those conditions without replacing advanced case categorization. |

### Work with business rules

| Tool | Purpose and business value |
|---|---|
| **Explore rule templates**<br>`get_business_rule_templates` | Start a business-rule proposal from the available guidance rather than a blank definition. This tool describes templates and their requirements for case-based processes. This helps you and the agent identify a supported starting point for the condition you want to review. |
| **Find existing rules**<br>`list_business_rules` | Understand which business rules already belong to a case-based process. This tool lists existing rules, including disabled ones. Reviewing that list helps you build on the current setup and avoid preparing a second rule for a requirement that is already represented. |
| **Review a selected rule**<br>`get_business_rule` | Connect a rule's name with what it actually defines. This tool retrieves the complete selected rule so that the agent can explain its conditions and settings. This gives you a stronger basis for deciding whether to keep it as it is or prepare a change. |
| **Create a rule**<br>`create_business_rule` | Capture a reviewed business condition as a new rule in a case-based process. This tool saves a supported rule definition after your confirmation. It helps turn an agreed requirement into part of the process configuration for subsequent use. |
| **Update a rule**<br>`update_business_rule` | Adapt an existing rule when the business requirement changes. This tool replaces the selected rule with the complete definition you reviewed and confirmed. Reviewing the full proposal helps preserve the intended conditions and severity settings as the rule evolves. |

## Related content

- [Create a Copilot Studio agent with process mining](process-mining-mcp-create-cps-agent.md)
- [Overview of process mining](process-mining-overview.md)
- [Prepare processes and data](process-mining-processes-and-data.md)
