---
keywords: Experience Platform;home;popular topics;query service;Query service;query;query editor;Query Editor;Query editor;
solution: Experience Platform
title: Query Service UI Guide
description: Adobe Experience Platform Query Service provides a user interface that can be used to write and execute queries, view previously executed queries, and access queries saved by users within your organization.
exl-id: 99ad25e4-0ca4-4bd1-b701-ab463197930b
TQID: 'https://experienceleague.adobe.com/tUz-nMRZ61kKfz-dc23gdX8dvwPd1nJMqgCc7BMt5jk'
product_v2:
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
feature_v2:
  - id: f6ac78a3-5b59-40f5-a37d-45df5303d3a3
    internal-label: Dashboards
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
---
# Query Service UI guide

The Adobe Experience Platform Query Service provides a user interface that can be used to write and execute queries, view previously executed queries, and access queries saved by users within your organization. To access the UI within [Adobe Experience Platform](https://platform.adobe.com), select **[!UICONTROL Queries]** in the left navigation. The [!UICONTROL Queries] [!UICONTROL Overview] appears.

![The Query Service workspace with Queries and the Overview tab highlighted.](../images/ui/overview/queries-overview.png)

## Overview {#overview}

The [!UICONTROL Overview] tab provides a streamlined entry point for working with queries and Data Distiller templates. Here, you can access all the features needed to write queries, explore datasets, and analyze audience data, to ensure a smooth workflow for your data analytics and audience insights. Use this overview to learn what you can achieve with Data Distiller and discover key metrics about your Query Service usage.

### Main panels {#main-panels}

Choose an action on the **[!UICONTROL Overview]** tab based on what you want to do:

- **Write SQL yourself:** Select **[!UICONTROL Create query]** to open the Query Editor.
- **Start from a plain-language request:** Select **[!UICONTROL Generate Query]** in the **[!UICONTROL Generate SQL with Coworker]** card. See [Generate SQL](#generate-sql-with-coworker).
- **Learn how to write queries:** Select **[!UICONTROL Learn more]** in the **[!UICONTROL Write queries]** card.
- **Explore advanced query capabilities:** Select **[!UICONTROL Get started]** in the **[!UICONTROL Discover Data Distiller]** card.

![The Query Service workspace with Create query, Learn more, and Get started highlighted.](../images/ui/overview/main-panels.png)

### Data Distiller capabilities {#data-distiller-capabilities}

The [!UICONTROL Data Distiller capabilities] section provides documentation links to more advanced Data Distiller features:

- **[[!UICONTROL Data exploration]](../use-cases/data-exploration.md)**: Learn how to explore, troubleshoot, and verify batch ingested data using SQL.
- **[[!UICONTROL Derived datasets for Experience Platform applications]](../data-distiller/derived-datasets/overview.md)**: Learn how to create derived datasets to support complex and diverse use cases that maximize your data utility.
- **[[!UICONTROL AI/ML pipelines]](../data-distiller/ml-feature-pipelines/overview.md)**: Learn about important concepts behind your preferred machine learning tools and how to build custom models that support your marketing use cases. This series of guides describes the necessary steps to build feature pipelines that prepare data from Experience Platform to feed custom models in your machine learning environment.
- **[[!UICONTROL SQL insights]](../data-distiller/sql-insights/overview.md)**: Learn about the key capabilities and required steps to develop an insights dashboard from SQL with Data Distiller.

![The Query Service workspace with the Data Distiller capabilities section highlighted.](../images/ui/overview/data-distiller-capabilities.png)

### Accelerators {#accelerators}

The **[!UICONTROL Accelerators]** tab in the Queries workspace provides a catalog of Adobe-authored, parameterized SQL templates for common analytical use cases. Each accelerator appears as a row in a table with a name, SQL preview, and metadata.

Select an accelerator to open it in the Query Editor. Provide parameter values and run the query to generate results. Accelerators are read-only and maintained by Adobe to ensure consistency. To modify the logic, create an editable copy using **[!UICONTROL Create custom template]**. See the [Data Distiller Accelerators](./accelerators.md) guide to learn how to discover, run, schedule, and customize accelerators.

### Recommended Data Distiller accelerators {#recommended-accelerators}

The **[!UICONTROL Recommended Data Distiller accelerators]** section on the Overview tab provides quick access to commonly used accelerators. These appear as cards and support two workflows:

- **Dashboard-linked accelerators** open in the Dashboards workspace with prebuilt visualizations. These do not require parameter input or manual query execution.
- **Query-based accelerators** open in the Query Editor, where you provide parameter values, run the query, or schedule it.

Select a card to open the accelerator. Use this section for quick access to common workflows, or navigate to the **[!UICONTROL Accelerators]** tab to browse the full catalog. For the complete list of accelerators and detailed instructions, see the [Accelerators tab](./accelerators.md#discovery-paths) or the [Data Distiller Accelerators guide](./accelerators.md).

The following dashboard-linked accelerators are available:
  
- **[[!UICONTROL Advanced audience overlaps]](../../dashboards/sql-insights-query-pro-mode/templates/overlaps.md)**: Analyze intersections between audiences to identify overlap patterns and refine segmentation. 
- **[[!UICONTROL Audience comparison]](../../dashboards/sql-insights-query-pro-mode/templates/comparison.md)**: Compare key metrics between two audiences, including size, composition, and changes over time. 
- **[[!UICONTROL Audience trends]](../../dashboards/sql-insights-query-pro-mode/templates/trends.md)**: Track how audience metrics change over time, including audience size and identity counts. 
- **[[!UICONTROL Audience identity overlaps]](../../dashboards/sql-insights-query-pro-mode/templates/identity-overlaps.md)**: Examine how identity types overlap within audiences to support identity stitching and segmentation accuracy.

![Query Service Overview showing the Data Distiller accelerators section with recommended accelerator cards.](../images/ui/overview/data-distiller-accelerators.png)

### Data Distiller examples {#data-distiller-examples}

Select a card to open documentation guides and examples to help you make the most of Data Distiller:

- **[[!UICONTROL Decile-based derived datasets]](../use-cases/deciles-use-case.md)**: Learn how to create decile-based derived datasets for segmentation and audience creation in Adobe Experience Platform. Using an airline loyalty scenario, it covers schema design, decile calculations, and query examples for ranking and aggregating data.
- **[[!UICONTROL Customer lifetime value]](../use-cases/customer-lifetime-value.md)**: Learn how to track and visualize customer lifetime value with Real-Time CDP and custom dashboards. Use these insights to develop strategies for acquiring new customers, retain existing ones, and maximize profit margins.
- **[[!UICONTROL Propensity score]](../use-cases/propensity-score.md)**: Learn how to determine propensity scores using machine-learning predictive models. This guide covers sending data for training, applying trained models with SQL, and predicting customer purchase likelihood.
- **[[!UICONTROL Consent analysis]](../../dashboards/insights-use-cases/consent-analysis.md)**: Learn how to analyze and track customer consent using Real-Time CDP, Query Service, and Data Distiller. This guide covers building consent dashboards, refining segmentation, tracking trends, and ensuring compliance, helping you build trust and deliver personalized experiences.
- **[[!UICONTROL Fuzzy match]](../use-cases/fuzzy-match.md)**: Learn how to perform a 'fuzzy' match on your Experience Platform data to find approximate matches and analyze string similarity across datasets. Follow this guide to save time and make your data more accessible. The example demonstrates how to match hotel room attributes between two travel agency datasets, showing how to efficiently match, compare, and reconcile large, complex datasets for consistency and accuracy.

![The Query Service workspace with the Data Distiller examples section highlighted.](../images/ui/overview/data-distiller-examples.png)

### Key metrics {#key-metrics}

The key metrics section displays visualizations of important data that helps you monitor Query Service usage. For each chart, you can select the ellipsis (`...`) in the top right followed by [!UICONTROL View more] to view either a tabulated form of the results, or download the data as a CSV file to view in a spreadsheet. For more details, refer to the [View more guide](../../dashboards/sql-insights-query-pro-mode/view-more.md).

#### Set a date filter {#set-date-filter}

To apply a global date filter for these visualizations, select the filter icon (![A filter icon.](../../images/icons/filter-icon-white.png)) and adjust the date range in the **[!UICONTROL Filters]** dialog. Apply this filter to tailor the displayed metrics for a specific time frame and enhance the relevance of your analysis.

![The Filters dialog for the key metrics charts in the Query Service Workspace.](../images/ui/overview/filters-dialog.png)

#### [!UICONTROL Distiller batch queries] {#distiller-batch-queries}

The [!UICONTROL Distiller batch queries] chart provides a breakdown of query activity by day, highlighting the number of processed CTAS and ITAS (interactive and scheduled) queries. The chart highlights patterns, such as spikes in interactive queries on certain days and the infrequent use of scheduled queries. Use these insights to optimize performance by identifying peak activity periods, refining scheduling strategies, and balancing query execution to improve workflow efficiency and resource utilization.

![The Distiller batch queries chart.](../images/ui/overview/distiller-batch-queries.png)

#### [!UICONTROL Compute hours consumed] {#compute-hours-consumed}

The [!UICONTROL Compute hours consumed] chart provides a day-by-day visualization of compute hours used to process Query Service operations. Use these compute hour trends to monitor resource consumption, identify high-demand periods, and optimize query execution to ensure efficient resource allocation and performance.

![The Compute hours consumed chart.](../images/ui/overview/compute-hours-consumed.png)

#### [!UICONTROL Data exploratory queries]

The [!UICONTROL Data exploratory queries] chart displays the number of SELECT queries processed on demand each day. This visualization highlights query activity trends, such as spikes in usage on specific days, to help you understand when your data exploration efforts are most active. Use these insights to monitor query usage patterns, balance workloads, and optimize resource allocation for exploratory data analysis. This analysis ensures more efficient use of Query Service and improved planning for high-demand periods.

![The Data exploratory queries chart.](../images/ui/overview/data-exploratory-queries.png)

## Use Coworker from the Queries workspace {#use-coworker}

To generate SQL, optimize an existing query, or diagnose a failed query, open Adobe CX Enterprise Coworker from the **[!UICONTROL Queries]** workspace. Each action opens a Coworker conversation in a new browser tab.

Before you begin, confirm that your organization has a Data Distiller entitlement and that you have access to Coworker. To open the **[!UICONTROL Queries]** workspace, you need the **[!UICONTROL Manage Queries]** permission. See [Query Service permissions](../packaging.md#query-service-permissions). Use datasets, queries, or templates that you already have permission to access.

### Generate SQL {#generate-sql-with-coworker}

Open **[!UICONTROL Queries]** in Experience Platform and choose a starting point:

- From **[!UICONTROL Overview]**, find the **[!UICONTROL Generate SQL with Coworker]** card and select **[!UICONTROL Generate Query]**.

  ![Generate Query button on the Generate SQL with Coworker card.](../images/ui/overview/coworker-generate-sql-card.png)

- To start from a blank Query Editor, select **[!UICONTROL Create query]**. In the **[!UICONTROL Generate SQL with Coworker]** panel, select **[!UICONTROL Try it]**.

  ![Dismiss and Try it buttons in the Generate SQL with Coworker panel.](../images/ui/overview/coworker-generate-sql-editor.png)

Describe what the query should return. Coworker can ask follow-up questions about your goal, datasets, filters, or time ranges before it generates SQL. If Coworker presents a questionnaire, [provide your query requirements](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/data-management/sql-data-prep#sql-questionnaire) or continue the conversation without completing it.

Review the generated SQL. You can ask Coworker to preview the results or refine the query.

### Optimize SQL {#optimize-sql-with-coworker}

Open **[!UICONTROL Queries]** in Experience Platform and find the query you want to optimize:

- From the **[!UICONTROL Scheduled Queries]** list, select the ellipsis (**[!UICONTROL More actions]**) in the query row. Then select **[!UICONTROL Optimize with Coworker]**. Coworker receives the query ID automatically.

  ![Optimize with Coworker command in the More actions menu for a scheduled query.](../images/ui/overview/coworker-optimize-query-menu.png)

- In **[!UICONTROL Scheduled Queries]**, select the query name to open the schedule details page. In the **[!UICONTROL Properties]** panel, select **[!UICONTROL Optimize with Coworker]**.

  ![Properties panel on the schedule details page with Optimize with Coworker below the Diagnose error button.](../images/ui/overview/coworker-schedule-properties.png)

- From the **[!UICONTROL Templates]** list, select the checkbox for the template. In the template details panel, select **[!UICONTROL Optimize with Coworker]**.

  ![A selected template checkbox and the Optimize with Coworker action in the template details panel.](../images/ui/overview/coworker-optimize-template-list.png)

- From **[!UICONTROL Templates]**, select the template name to open it in the Query Editor. In the editor's side panel, select **[!UICONTROL Optimize with Coworker]**. Coworker receives the template SQL automatically.

  ![A saved query open on the Edit tab with Optimize with Coworker in the Query Editor side panel.](../images/ui/overview/coworker-optimize-template-editor.png)

Coworker assesses your SQL for performance improvements. Review its recommendations and verify that the optimized SQL produces the intended results before updating your query.

### Diagnose a failed query {#diagnose-query-with-coworker}

In Experience Platform, open **[!UICONTROL Queries]** and select **[!UICONTROL Scheduled Queries]**. Use either of these paths:

- In the **[!UICONTROL Last run status]** column, select the Coworker icon (![Coworker symbol.](../images/ui/overview/coworker-icon.png)) next to **[!UICONTROL Failed]** for the query you want to troubleshoot.

  ![Coworker icon beside the Failed status in a Scheduled Queries row.](../images/ui/overview/coworker-diagnose-query-list.png)

- Select the query name to open the schedule details page. If the latest run failed, select **[!UICONTROL Diagnose error]** in the **[!UICONTROL Query failed on the last run]** alert in the **[!UICONTROL Properties]** panel.

Coworker can explain why the query failed and suggest a fix. Review the explanation and any suggested SQL before you change or rerun the query.

For more ways to work with SQL in Coworker, see [Prepare and manage data with SQL](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/data-management/sql-data-prep).

## Query Editor

Use the Query Editor to write and execute queries without using an external client. Select **[!UICONTROL Create Query]** to open the Query Editor and create a new query. You can also access the Query Editor by selecting a query from the **[!UICONTROL Log]** or **[!UICONTROL Templates]** tabs. If you select a previously executed or saved query, the Query Editor opens and displays the SQL for your selected query.

![The Queries dashboard with Create Query highlighted.](../images/ui/overview/overview-create-query.png)

As you type in the Query Editor, the editor automatically completes SQL reserved words, tables, and field names within tables. When you have finished writing your query, select the play icon (![The play icon.](../../images/icons/play.png)) to run the query. The **[!UICONTROL Console]** tab below the editor shows what Query Service is currently doing, and indicates when a query has been returned. The **[!UICONTROL Result]** tab, next to [!UICONTROL Console], displays the query results. See the [Query Editor guide](./user-guide.md) for more information on using the Query Editor.

![The Query Editor workspace.](../images/ui/overview/query-editor.png)

### About the Results tab {#results-tab}

The [!UICONTROL Result] tab displays the tabular output of your query after execution. Use this tab to review results, validate output, and take follow-up actions directly in the interface. From this view, you can:

- Download results in CSV, XLSX, or JSON format for offline analysis. See [Download query results](./user-guide.md#download-query-results).
- View results in full screen to examine large tables or wide datasets in a resizable grid layout. See [View results in full screen](./user-guide.md#view-results).
- Copy results to your clipboard in CSV format for quick pasting into spreadsheet applications. See [Copy results](./user-guide.md#copy-results).

These features are designed to support seamless data validation, reporting, and sharing workflows—all without leaving the Query Editor.

### Parameterized queries {#parameterized-queries}

Query Editor supports parameterized queries, which allow you to insert variables into your SQL statements and dynamically assign values at runtime. This feature helps simplify reusable queries and improve flexibility in workflows.

You can define parameters when writing queries, then assign values through the [!UICONTROL Query parameters] tab before running them. Parameterized queries are especially useful for scheduled queries or query templates shared across your organization.

To learn how to define and use parameters, see [Parameterized queries in Query Editor](./parameterized-queries.md).

## Scheduled queries {#scheduled-queries}

Queries that have already been saved as a template can be scheduled to run on a regular cadence. When scheduling a query, you can choose the frequency of runs, the start and end date, the day of the week the scheduled query runs, as well as the dataset to export the query to. Query schedules are set using Query Editor.

To learn how to schedule a query through the UI, see the [scheduled queries guide](./user-guide.md#scheduled-queries). To learn how to add schedules using the API, please read the [scheduled queries endpoint guide](../api/scheduled-queries.md).

Once a query has been scheduled, it appears in the list of scheduled queries on the [!UICONTROL Scheduled Queries] tab. Full details regarding the query, runs, creator, and timings can be found by selecting a scheduled query from the list.

![The Queries workspace with the Scheduled Queries tab highlighted and displaying rows of query schedules.](../images/ui/overview/scheduled-queries.png)

| Column | Description |
| --- | --- |
| **[!UICONTROL Name]** | The name field is either the template name or the first few characters of your SQL query. Any query created through the UI with the Query Editor is named at inception. If the query was created through the API, then the name of the query is a snippet of the initial SQL used to create the query. |
| **[!UICONTROL Template]** | The template name of the query. Select a template name to navigate to the Query Editor. The query template is displayed in the Query Editor for convenience. If there is no template name, the row is marked with a hyphen and there is no ability to redirect to the Query Editor to view the query.   |
| **[!UICONTROL SQL]** | A snippet of the SQL query.  |
| **[!UICONTROL Run frequency]** |  This column indicates the cadence at which your query is set to run. The available values are `Run once` and `Scheduled`. Queries can be filtered according to their run frequency. |
| **[!UICONTROL Created by]** | The name of the user who created the query.  |
| **[!UICONTROL Created]** |  The timestamp when the query was created, in UTC format.  |
| **[!UICONTROL Last run timestamp]** | The most recent timestamp when the query was run. This column highlights whether a query has been executed according to its current schedule. |
| **[!UICONTROL Last run status]** | The status of the most recent query execution. The three status values are: `successful` `failed` or `in progress`.|

See the documentation for more information on how to [monitor queries through the Query Service UI](./monitor-queries.md).

## Templates {#browse}

The **[!UICONTROL Templates]** tab shows queries saved by users in your organization. It is useful to think of these as query projects, as queries saved here may still be under construction. Queries displayed on the **[!UICONTROL Templates]** tab also display as run queries in the **[!UICONTROL Log]** tab if they have been previously executed by Query Service.

![A zoomed in view of the Queries dashboard Templates tab displaying several saved queries.](../images/ui/overview/templates.png)

| Column | Description |
| --- | --- |
| **[!UICONTROL Name]** | The name field is either the query name created by the user or the first few characters of your SQL query. Any query created through the UI with the Query Editor is named at inception. If the query was created through the API then the name of the query is a snippet of the initial SQL used to create the query. You can select the query name to open the query in the Query Editor. You can also use the search bar to search for the [!UICONTROL Name] of a query. Searches are case sensitive. |
| **[!UICONTROL SQL]** | The first few characters of the SQL query. Hovering over the code displays the full query. |
| **[!UICONTROL Modified by]** | The last user who modified the query. Any user in your organization with access to Query Service can modify queries. |
| **[!UICONTROL Last modified]** | The date and time of the last modification to the query, in the browser's time zone. |

See the [query templates](./query-templates.md) documentation for more information on templates in the Experience Platform UI.

## Log {#log}

The **[!UICONTROL Log]** tab provides a list of queries that have previously been executed. By default, the log lists the queries in reverse chronology.

![A zoomed in view of the Queries dashboard Log tab displaying a list of queries in reverse chronological order.](../images/ui/overview/log.png)

| Column | Description |
| --- | --- |
| **[!UICONTROL Name]** | The query name, consisting of the first several characters of the SQL query. Select the template name to open the [!UICONTROL Query log details] view for that run. You can use the search bar to search on the name of a query. Searches are case sensitive. |
| **[!UICONTROL Start time]** | The time that the query was executed. |
| **[!UICONTROL Complete time]** | The time that the query run completed. |
| **[!UICONTROL Status]** | The current status of the query. |
| **[!UICONTROL Dataset]** | The input dataset used by the query. Select the dataset to go to the input dataset details screen. |
| **[!UICONTROL Client]** | The client used for the query. |
| **[!UICONTROL Created by]** | The name of the person who created the query. |

>[!NOTE]
>
>Select the pencil icon (![A pencil icon.](/help/images/icons/edit.png)) from any row of the query log to navigate to the Query Editor. The query is pre-populated for convenient editing.

See the [query logs documentation](./query-logs.md) for more information on the log files automatically generated by a query event.

## Credentials

The **[!UICONTROL Credentials]** tab displays both your expiring and non-expiring credentials. For more information on how to use these credentials to connect with external clients, please read the [credentials guide](../clients/overview.md).

![The Queries dashboard with the Credentials tab highlighted.](../images/ui/overview/credentials.png)

## Administration {#admin}

Use the **[!UICONTROL Admin]** tab to monitor and manage concurrent Query Editor sessions across your organization. This capability is intended for administrators and is not required for writing or running queries.

From the **[!UICONTROL Admin]** tab, administrators can view active sessions across sandboxes and end idle sessions to free shared capacity. This action does not interrupt queries that are actively running. See the [Manage Query Service sessions guide](session-management.md) for detailed instructions and permission requirements.

## Next steps

Now that you are familiar with the Query Service user interface on [!DNL Experience Platform], you can access Query Editor to start creating your own query projects to share with other users in your organization. For more information on authoring and running queries in Query Editor, see the [Query Editor user guide](./user-guide.md).
