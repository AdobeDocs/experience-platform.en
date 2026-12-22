---
title: Query Templates
description: Query templates are reusable saved SQL queries that can be reused by other users to save time and effort. They can be created using the Query Editor or the Query Service API and are available for use on all Experience Platform datasets.
exl-id: e74d058f-bb89-45ed-83cc-2e3a33401270
TQID: https://experienceleague.adobe.com/062tOtRs7XMWwNdV6KX34V5xYxI2c4HQWWNDf29G9js
product_v2:
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
---
# Query Templates

Adobe Experience Platform Query Service allows you to save and reuse SQL code in the form of query templates. Templates save effort by avoiding the repetition of commonly performed tasks. You can share templates within your organization and easily change the query values without needing to access or understand the underlying SQL.

This document provides the information required to create query templates in Query Service.

## Prerequisites

You must have the [!UICONTROL Manage queries] permission enabled to access the Query Editor and view the queries dashboard within the Experience Platform UI. The permission is enabled through the Adobe [Admin Console](https://adminconsole.adobe.com/). Please contact your organization's administrator if you do not have administrator privileges to enable this permission. See the access control documentation for [full instructions on adding permissions through Admin Console](../../access-control/home.md).

## Create a query template

You can create query templates through two methods, either by making a POST request to the Query Service API `query-templates` endpoint, or by writing, naming, and saving a query through the Query Editor.

### Use the Query Editor to author and save a query as a template

See the documentation for instructions on how to use the Query Editor to [write](./user-guide.md#query-authoring) and [save queries](./user-guide.md#saving-queries). Once you have named and saved your query, it is available to be reused as a query template from the [!UICONTROL Templates] tab.

### Create a template from a Data Distiller accelerator {#create-from-accelerator}

Data Distiller accelerators are read-only. To modify an accelerator, create an editable template from it in the Query Editor.

Open an accelerator, then select **[!UICONTROL Create custom template]** to clone the SQL. Save the template to add it to the **[!UICONTROL Templates]** tab. The cloned template is fully editable and can be run, scheduled, or modified as needed.

See the [Data Distiller Accelerators](./accelerators.md#create-custom-template) guide for detailed instructions.

>[!TIP]
>
>When you save a query in the Query Editor, a confirmation message pops up to notify you of the successful action. This popup message contains a link that provides a convenient way to navigate to the queries scheduling workspace. See the [schedule queries documentation](./query-schedules.md) to learn how to run queries on a custom cadence.

## Browse query templates {#browse}

From the Queries workspace of the Experience Platform UI, select **[!UICONTROL Templates]** to display the list of available saved queries.

![The queries workspace with the Templates tab highlighted.](../images/ui/query-templates/query-templates.png)

To find relevant template information, select any query template from the available list to open the details panel.

![The details panel in the queries workspace with the query ID highlighted.](../images/ui/query-templates/details-panel.png)

From the details panel you can execute the following actions:

* Select **[!UICONTROL Run as CTAS]** to create a new table by selecting data from an existing table or tables. This option is only available if you have a SELECT query.
* Select **[!UICONTROL Add schedule]** to begin editing your schedule for your query template. 
* Select **[!UICONTROL View schedule]** to navigate to the [!UICONTROL Schedules] tab of the Query Editor. This view contains any schedule information associated with the query.
* Select **[!UICONTROL Delete query]** to delete the template.
* Select **[!UICONTROL Optimize with Coworker]** to identify opportunities to improve query performance.
* Select the template name to navigate to the Query Editor where the SQL is pre-populated for editing. 

If a saved query runs slowly or you want to check its performance before scheduling it, [ask Coworker to review the SQL](./overview.md#optimize-sql-with-coworker). Review the suggested SQL and verify that it produces the intended results before updating the template.

### Use the Query Service API to create a template

See the documentation for instructions on [how to make a query template](../api/query-templates.md#create-a-query-template) using the Query Service API. The details for a newly created query template are contained in the response body.

>[!NOTE]
>
>Templates created using the API are also visible in the Experience Platform UI Query Service Templates tab.

## Next steps

By reading this document, you now have a better understanding of how to create query templates in Query Service. See the [UI overview](./overview.md), or the [Query Service API guide](../api/getting-started.md) to learn more about Query Service capabilities. 

See the [scheduled queries endpoint guide](../api/scheduled-queries.md) to learn how to schedule queries using the API, or the [Query Editor guide](./user-guide.md#scheduled-queries) for the UI.
