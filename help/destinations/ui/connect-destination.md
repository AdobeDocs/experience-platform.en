---
title: Create a New Destination Connection
type: Tutorial
description: Learn how to connect to a destination in Adobe Experience Platform, enable alerts, and set up marketing actions for your connected destination.
exl-id: 56d7799a-d1da-4727-ae79-fb2c775fe5a5
TQID: 'https://experienceleague.adobe.com/NbcgU4Ozh6CMWqCkAKn7hWMF-r6MGv0vih-mrwNWAvs'
product_v2:
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
topic_v2:
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
---

# Create a new destination connection

Connect [!DNL Adobe Experience Platform] to a destination to activate audiences or export datasets. This guide covers account setup, export settings, alerts, and marketing actions.

## Connection prerequisites {#overview}

You need the following [access control permissions](/help/access-control/home.md#permissions) to connect to a destination:

* Destination connections: **[!UICONTROL View Destinations]** and **[!UICONTROL Manage Destinations]**.
* Connections to destinations that support dataset exports: **[!UICONTROL View Destinations]** and **[!UICONTROL Manage and Activate Dataset Destinations]**.

Read the [access control overview](/help/access-control/ui/overview.md) or contact your product administrator to obtain the required permissions.

## Find your destination {#setup}

The actions vary based on existing connections and the types of data you can export.

1. Go to **[!UICONTROL Connections]** > **[!UICONTROL Destinations]**, and select the **[!UICONTROL Catalog]** tab.

   ![The destination catalog in [!DNL Experience Platform] lists destination cards and filters for supported data types.](../assets/ui/connect-destinations/catalog.png){width="750" zoomable="yes"}

1. Select the available action for your destination:

   * **[!UICONTROL Set up]**: Create a connection before you activate audiences or export datasets.
   * **[!UICONTROL Activate]**: Use an existing connection to activate audiences or export datasets.
   * **[!UICONTROL Activate audiences]**: Use an existing connection to activate audiences.
   * **[!UICONTROL Export datasets]**: Use an existing connection to export datasets.

   For details, read about [destination catalog controls](/help/destinations/ui/destinations-workspace.md#catalog).
   For dataset-only destinations, read the connection instructions in the [destination catalog](/help/destinations/catalog/overview.md).

   ![The destination catalog highlights [!UICONTROL Set up] on a destination card.](../assets/ui/connect-destinations/set-up.png){width="750" zoomable="yes"}

1. If you selected **[!UICONTROL Set up]**, continue to [authenticate to the destination](#authenticate).

   If you selected **[!UICONTROL Activate]** or **[!UICONTROL Activate audiences]**, select **[!UICONTROL Configure new destination]** from the list of existing connections.

   ![The list of existing destination connections highlights [!UICONTROL Configure new destination].](../assets/ui/connect-destinations/configure-new-destination.png){width="750" zoomable="yes"}

## Authenticate to the destination {#authenticate}

>[!CONTEXTUALHELP]
>id="platform_destinations_account_name"
>title="Account name"
>abstract="A descriptive name for this destination account. Use a distinct name to distinguish connections to the same destination."

Depending on the destination, sign in on its website or enter credentials in [!DNL Experience Platform].

Enter the following account details for a new connection. These fields are available for all destinations.

* **[!UICONTROL Account name]**: Enter a distinct name to identify this destination account.
* **[!UICONTROL Description]** (optional): Describe the connection purpose or other details that distinguish this account.

Read the steps to sign in to your destination, such as [Amazon S3](/help/destinations/catalog/cloud-storage/amazon-s3.md#authenticate) or [Facebook](/help/destinations/catalog/social/facebook.md#authenticate).

The [!DNL Amazon S3] form includes required credentials and an optional encryption key.

![The [!DNL Amazon S3] authentication form includes account details, access key credentials, an encryption key field, and [!UICONTROL Connect to destination].](../assets/ui/connect-destinations/s3-new-acc.png){width="400" zoomable="yes"}

## Set up connection parameters {#set-up-connection-parameters}

Use an existing account or set up a new account.

Each destination has its own settings. For [!DNL Amazon S3], provide **[!UICONTROL Bucket name]** and **[!UICONTROL Folder path]** to specify where to export files.

The examples show settings for [!DNL Amazon S3] and [!DNL The Trade Desk]. Read the setup steps for your destination: [Google Customer Match](/help/destinations/catalog/advertising/google-customer-match.md#connect), [The Trade Desk](/help/destinations/catalog/advertising/tradedesk.md#connect), or [Amazon S3](/help/destinations/catalog/cloud-storage/amazon-s3.md#destination-details).

>[!BEGINTABS]

>[!TAB Amazon S3]

For [!DNL Amazon S3], specify the export location, file type, and compression format.

![The [!DNL Amazon S3] connection form includes data type, name, description, bucket name, folder path, file type, and compression format.](../assets/ui/connect-destinations/connect-destination-amazons3-example.png){width="400" zoomable="yes"}

>[!TAB The Trade Desk]

For [!DNL The Trade Desk], provide the account details and select a server location.

![The [!DNL The Trade Desk] connection form shows a connected account and fields for name, description, account identifier, and server location.](../assets/ui/connect-destinations/connect-destination-trade-desk-example.png){zoomable="yes"}

>[!ENDTABS]

### Configure exported file formatting {#file-formatting-and-compression-options}

For file-based destinations, configure the format and compression of exported files. Read the [file formatting options guide](/help/destinations/ui/batch-destinations-file-formatting-options.md) for available settings.

![File formatting settings include file type, delimiter, quote character, escape character, empty value, and null value.](/help/destinations/assets/ui/connect-destinations/file-formatting-options.png){zoomable="yes"}

### Choose the export data type {#segment-activation-or-dataset-exports}

Some file-based destinations support people, account, and prospect audiences. You can also export datasets. Choose the type of data to export: [people audiences](/help/destinations/ui/activate-batch-profile-destinations.md), [account audiences](/help/destinations/ui/activate-account-audiences.md), [prospect audiences](/help/destinations/ui/activate-prospect-audiences.md), or [datasets](/help/destinations/ui/export-datasets.md).

* In **[!UICONTROL Data type]**, select the type of data to export.

>[!NOTE]
>
>For dataset exports, use compression for JSON files. You can export [!DNL Parquet] files with or without compression.

![The [!UICONTROL Data type] options are datasets, people lists, prospects, and audiences, with audiences selected.](/help/destinations/assets/ui/connect-destinations/data-type-selection.png){zoomable="yes"}

### Enable destination alerts {#enable-alerts}

With optional dataflow alerts, you can track the status of each flow run, including success or failure. Alerts vary for file-based and streaming destinations. Read [Subscribe to in-context destination alerts](/help/destinations/ui/alerts.md) for details.

1. Select the destination dataflow alerts that you want to receive.
1. Select **[!UICONTROL Next]**.

![The destination connection form lists alert subscriptions for flow run delays, failures, successes, starts, and exceeded activation skipped rates.](../assets/ui/connect-destinations/subscribe-to-alerts.png){width="500" zoomable="yes"}

## Select marketing actions {#select-marketing-actions}

Marketing actions describe how you plan to use the data you export. Use Adobe-defined marketing actions or create your own. Read the [data usage policies overview](/help/data-governance/policies/overview.md) for more information.

1. Select the marketing actions that apply to the data you want to export.
1. Choose how to continue:

   * Select **[!UICONTROL Save & exit]** to save the destination configuration.
   * Select **[!UICONTROL Create]** to proceed to the audience data [activation flow](/help/destinations/ui/activation-overview.md).

![The destination configuration lists marketing actions and shows [!UICONTROL Save & exit] and [!UICONTROL Create].](../assets/ui/connect-destinations/governance.png){width="500" zoomable="yes"}

## Next steps {#next-steps}

After you create a connection, [activate audiences](/help/destinations/ui/activation-overview.md) or [export datasets](/help/destinations/ui/export-datasets.md) to your destination.

Read about required inputs and available options in the [destination catalog](/help/destinations/catalog/overview.md).

*This article was generated using AI and may contain inaccuracies.* ([Generative AI Terms](https://www.adobe.com/legal/licenses-terms/adobe-gen-ai-user-guidelines.html)).