---
title: Real-Time Customer Profile with Unstructured Data
description: Learn how to use Real-Time Customer Profile with unstructured data, which lets you have access to unprocessed data. This lets you better personalize conversations since the customer context can be shared across multiple platforms.
---

# Personalize customer conversations and activate customer intent using Real-Time Customer Profile with unstructured data

>[!AVAILABILITY]
>
>This feature is currently in **beta**. The functionality and documentation are subject to change. To participate in this beta, contact Adobe Customer Care or your account representative.

In Adobe Experience Platform, you can consolidate your customer data into a unified view by combining data from multiple channels with Real-Time Customer Profile. Real-Time Customer Profile with unstructured data extends existing customer profiles with conversational and other text-based customer data. This lets customer-facing agents use configured profile context and conversation history, and lets marketers define signals for audience qualification and downstream personalization.

## Understanding Profile with unstructured data {#understanding}

Real-Time Customer Profile currently combines structured data from multiple channels, including online, offline, CRM, and third party, consolidating this data into a unified view that offers an actionable and timestamped account of every customer interaction. However, this doesn't cover unstructured data ingestion, meaning data from conversations, transcripts, or other multi-modal data (such as PDFs or images) are unavailable to be used with Profile.

Profile with unstructured data makes conversational and other text-based customer data available for customer context and signal extraction, letting you personalize interactions across supported agents and channels.

Profile with unstructured data provides the following capabilities to Experience Platform customers:

- **Understand customer intent**: Ingest conversations, messaging, search queries, call transcripts, surveys, and other text-based interactions to enrich the existing customer profile.
- **Personalize conversations**: Combine profile attributes, audience membership, and conversation history together so Brand Concierge and other customer-facing agents can deliver personalized experiences with continuity across agents, sessions, devices, and channels.
- **Activate intent in real time**: Extract marketer-defined signals from conversations and activate them through audiences, journeys, and personalization. These downstream activations can be used throughout Experience Platform, including Adobe Journey Optimizer and Target.

## Use cases {#use-cases}

Profile with unstructured data lets you use conversational data as an activation signal for further engagements, which allows you to more easily drive inbound personalizations and outbound activations. As a result, you can use these profiles in a variety of use cases.

### Conversational personalization

>[!BEGINTABS]

>[!TAB Retail]

A shopper asks for workout clothing. The conversational AI agent can leverage Profile with unstructured data to tailor their recommendations based off of the shopper's loyalty tier, activewear preferences, and known interests.

>[!TAB Travel and hospitality]

A traveler asks what trip would best suit them. The conversational AI agent can leverage Profile with unstructured data to tailor their recommendations based off of the user's preferred departure airport, loyalty status, and travel preferences.

>[!TAB Financial services]

A customer asks about credit cards. The conversational AI agent can leverage Profile with unstructured data to tailor their recommendations based off of their relationship tier and existing card holdings to compare different cards.

>[!TAB Telecommunications]

A subscriber asks about phones and plans. The conversational AI agent can leverage Profile with unstructured data to tailor their recommendations based off of their current plan, existing device, and loyalty status.

>[!TAB Automotive]

A visitor to a car dealership has previously shown interest in financing options. The conversational AI agent can leverage Profile with unstructured data to use that known interest and bring in relevant loan and leasing options to the conversation.

>[!TAB B2B]

A visitor previously showed interest in tax-advisory services. The conversational AI agent can leverage Profile with unstructured data to tailor their recommendations and recommend relevant services.

>[!ENDTABS]

### Signal extraction and activation

>[!BEGINTABS]

>[!TAB Retail]

A shopper mentions training for a trail half-marathon in freezing, windy conditions. Profile with unstructured data can extract the outdoor-performance intent for audience qualification, and send relevant apparel offers on the website and by email for cold-weather training apparel.

>[!TAB Travel and hospitality]

A traveler describes an anniversary trip to Japan, including interest in a traditional ryokan, onsen, and tea ceremony. Profile with unstructured data can extract this Japan interest for audience qualification and present relevant travel offers, including a personalized website banner and an anniversary "getaway" email.

>[!TAB Financial services]

A customer mentions wanting to review their retirement savings. Profile with unstructured data can extract this "retirement planning" intent for audience qualification, and set up personalized follow ups including a website invitation or email encouraging an appointment with their assigned advisor.

>[!TAB Telecommunications]

A subscriber describes their phone with poor battery life and a cracked screen, mentioning that they're ready to upgrade their phone. Profile with unstructured data can extract the intent of "ready to upgrade their device", and set up personalized offers including trade-in opportunities through the website or by email.

>[!TAB Automotive]

A visitor mentions that their lease for their car ends soon, so they need to get a new car. Profile with unstructured data can extract the car replacement intent, and offer personalized financial offers when the visitor returns to the site.

>[!TAB B2B]

A visitor says that their business needs to close its annual books and file taxes. Profile with unstructured data can extract the intent of year-end-close and offer recommendations of relevant accounting and tax services.

>[!ENDTABS]

### Continuity

>[!BEGINTABS]

>[!TAB Cross-agent (Retail)]

A shopper mentions to a shopping assistant that they needs a jacket for cold weather trail running. Later, they ask a customer service AI agent about sizing. Profile with unstructured data lets the service agent use data from prior conversation history and customer context, so the shopper doesn't need to repeat their requirements.

>[!TAB Cross-channel (Travel and hospitality)]

A traveler discusses an anniversary trip to Japan with a website's conversational AI agent, sharing preferred dates and an interest in a traditional ryokan. Later, the traveler contacts the brand through WhatsApp. When both interactions are linked to the traveler's identity, the WhatsApp agent can use Profile with unstructured data shares the website conversation with the WhatsApp agent, letting it continue planning rather than restart discovery.

>[!TAB Cross-device (Retail)]

A shopper chats anonymously with a conversational AI agent on his laptop about clothing for cold weather trail running, then logs in before leaving. Later, the user signs in on their phone. Once the anonymous conversation is linked to their signed-in identity, Profile with unstructured data makes this anonymous conversation available across devices, letting the agent continue the discussion.

>[!TAB Cross-session (automotive)]

A customer discusses vehicle options, budget, and an upcoming lease expiration to a conversational AI agent. The user then returns a few days later and starts a new conversation. Profile with unstructured data makes the previous conversation's history available, so the agent can resume the search based off of the discussion.

>[!ENDTABS]

## Sample flow {#sample-flow}

Consider a retailer that sells clothing and outdoor apparel.

In this scenario, a customer, John, visits the retailer's site and starts a conversational AI agent to ask for workout clothing recommendations. Since John is signed in, Profile with unstructured data can provide the configured customer context, including his Gold loyalty tier, activewear preferences, and interest in outdoor sports. The agent can then use this context to further tailor its recommendations.

John then states "I am training for a half marathon, and mornings are freezing and windy. I need something that can keep me warm without overheating." The agent can now combine John's stated needs with his existing preferences to recommend a suitable apparel, such as a lightweight, wind-resistant running jacket.

Additionally, Experience Platform uses Profile with unstructured data to detect a marketer-defined "Outdoor performance" intent signal from the conversations. As a result, this signal lets John qualify for an "Outdoor Performance Intent" audience, and support subsequent personalized experiences.

For example, the retailer can use the "Outdoor Performance Intent" audience to show John a cold weather training offer when he returns to the website, or send a personalized email through an application such as Adobe Journey Optimizer. With the appropriate audience and journey configured, this email can feature both relevant running apparel as well as a Gold member double points offer.

## Beta prerequisites {#prerequisites}

To use Profile with unstructured data, you **must** meet the following prerequisites:

- Already an existing Real-Time CDP or Adobe Journey Optimizer user
- Do **not** have the Healthcare Shield add-on

If you fulfill all of these prerequisites, contact Adobe Customer Care for more information on requesting enablement for Profile with unstructured data.

## Requirements {#requirements}

Before setting up Profile with unstructured data, complete these prerequisites in the organization and sandbox you intend to use:

- Enable [Identity Graph Linking Rules](/help/identity-service/identity-graph-linking-rules/overview.md).
- Create a separate dataset for structured profile context, enable it for [!DNL Real-Time Customer Profile], and ingest at least one profile.
- Obtain permission to manage the schemas, datasets, and source connections required for your ingestion path.
- Agree on the customer identity namespace and apply your organization's consent, access, and retention requirements.

The structured dataset supplies profile context. Do not use the unstructured conversation dataset for this prerequisite.

>[!IMPORTANT]
>
>For all three ingestion paths, do not enable unstructured data schemas or datasets for standard [!DNL Real-Time Customer Profile].
>Do not enable the unstructured data datasets for [!DNL Identity Service].
>Defining an identity field or providing `identityMap` does not require enabling these datasets for either service.
>Enablement for unstructured data support in [!DNL Real-Time CDP] is separate from the standard **[!UICONTROL Profile]** control.

After beta enablement, ingest unstructured data, configure profile context, and configure signals for activation.

## Ingest unstructured data {#ingest}

>[!NOTE]
>
>You can ingest unstructured data through all cloud storage sources in the sources catalog.

The following table lists cloud storage sources from the [sources catalog](/help/sources/home.md#sources-catalog) and their ingestion types.

| Cloud storage source | Ingestion type |
| --- | --- |
| [Amazon Kinesis](/help/sources/connectors/cloud-storage/kinesis.md) | Streaming |
| [Amazon S3](/help/sources/connectors/cloud-storage/s3.md) | Batch |
| [Apache HDFS](/help/sources/connectors/cloud-storage/hdfs.md) | Batch |
| [Azure Blob Storage](/help/sources/connectors/cloud-storage/blob.md) | Batch |
| [Azure Data Lake Storage Gen2](/help/sources/connectors/cloud-storage/adls-gen2.md) | Batch |
| [Azure Event Hubs](/help/sources/connectors/cloud-storage/eventhub.md) | Streaming |
| [Azure File Storage](/help/sources/connectors/cloud-storage/azure-file-storage.md) | Batch |
| [Data Landing Zone](/help/sources/connectors/cloud-storage/data-landing-zone.md) | Batch |
| [FTP](/help/sources/connectors/cloud-storage/ftp.md) | Batch |
| [Google Cloud Storage](/help/sources/connectors/cloud-storage/google-cloud-storage.md) | Batch |
| [Google PubSub](/help/sources/connectors/cloud-storage/google-pubsub.md) | Streaming |
| [Oracle Object Storage](/help/sources/connectors/cloud-storage/oracle-object-storage.md) | Batch |
| [SFTP](/help/sources/connectors/cloud-storage/sftp.md) | Batch |

Choose an ingestion path based on the source of your conversations.
Source ingestion and processing for unstructured data support in [!DNL Real-Time CDP] are separate operations.

Enable unstructured data support in [!DNL Real-Time CDP] to make datasets eligible for conversation storage and signal extraction.
Enablement does not confirm that conversations have been processed.

| Source | Resources you configure | Resources created by the system | Enablement for unstructured data support in [!DNL Real-Time CDP] |
| --- | --- | --- | --- |
| Standard raw text | Schema, dataset, source connection, and field mappings | Resources provisioned by your selected source connector | Arrange enablement for your dataset with Adobe. |
| [!DNL WhatsApp Business] | Source account, dataflow, and webhook configuration | Schema, dataset, and field mappings | The system sets `semanticProfile.enablement.status` to `READY`. |
| [!DNL Brand Concierge] conversations | [!DNL Brand Concierge] setup | Schemas and datasets for prompts, responses, and feedback | The system sets `semanticProfile.enablement.status` to `READY`. |

>[!BEGINTABS]

>[!TAB Standard raw text]

Use this path for completed transcripts, conversations, notes, and reviews with a customer identity and text content.
For completed chat transcripts, model one completed session as one event. Prepare the complete transcript before delivery.

### Create a schema {#raw-text-schema}

Create an XDM ExperienceEvent schema with the standard **[!UICONTROL Unstructured Content Details]** field group.
Follow the [schema creation tutorial](/help/xdm/tutorials/create-schema-ui.md), with these requirements:

1. Select the **[!UICONTROL Experience Event]** class when creating the schema.
1. Add **[!UICONTROL Unstructured Content Details]** from the standard field groups.
1. Confirm that `unstructuredContent.identity` and `unstructuredContent.rawText` are strings.
1. Configure the customer identity using an identity descriptor or `identityMap`.
1. Save the schema without enabling **[!UICONTROL Profile]**.

For the example in this guide, select `unstructuredContent.identity` and select **[!UICONTROL Identity]** in **[!UICONTROL Field properties]**.
Choose **[!UICONTROL Email]** under **[!UICONTROL Identity namespace]**, leave **[!UICONTROL Primary identity]** unchecked, and select **[!UICONTROL Apply]**.
Save the schema. Use the namespace agreed for your customer identities rather than assuming every source uses email.

Read [Define identity fields](/help/xdm/ui/fields/identity.md) and [Identity namespaces](/help/identity-service/features/namespaces.md) for identity configuration details.
Do not follow generic instructions to enable this schema for [!DNL Real-Time Customer Profile].

The XDM ExperienceEvent class supplies the required `_id` and `timestamp` fields.
The [Unstructured Content field group definition](https://github.com/adobe/xdm/blob/master/components/fieldgroups/experience-event/experienceevent-unstructured-content.schema.json){target="_blank"} supplies the transcript fields.

#### Arrange unstructured data support in Real-Time CDP {#raw-text-enablement}

Enable unstructured data support in [!DNL Real-Time CDP] for each standard raw text dataset, including transcripts delivered through [!DNL Amazon S3].
Before starting the initial load, contact Adobe Customer Care to confirm the supported enablement procedure for your organization and sandbox.
Provide your organization ID, sandbox, dataset ID, identity namespace, source, and completed transcript model.
Ask Adobe to confirm the required channel metadata and whether existing batches need additional processing.

Keep channel metadata separate from enablement for unstructured data support in [!DNL Real-Time CDP].
Do not use the standard **[!UICONTROL Profile]** control for either operation.
After enablement, [inspect the dataset metadata](#verify-semantic-enablement) and verify conversation availability separately.

#### Prepare transcript records {#raw-text-records}

Prepare one row per completed session. The following example maps four source columns to the required event and transcript fields.

| Source column | Example value | Target XDM field |
| --- | --- | --- |
| `session_id` | `chat-session-001` | `_id` |
| `session_end_time` | `2026-10-29T18:03:00Z` | `timestamp` |
| `email` | `amina@example.com` | `unstructuredContent.identity` |
| `transcript` | Complete transcript as a string | `unstructuredContent.rawText` |

The mapped record has the following structure. This synthetic transcript contains one exchange for readability.

```json
{
  "_id": "chat-session-001",
  "timestamp": "2026-10-29T18:03:00Z",
  "unstructuredContent": {
    "identity": "amina@example.com",
    "rawText": "[{\"speaker\":\"user\",\"content\":\"Do you offer delivery?\"},{\"speaker\":\"assistant\",\"content\":\"Yes, delivery is available.\"}]"
  }
}
```

Keep the complete transcript in `rawText` as a string, not an array or object.
Serialized messages are one possible text representation. The source connector does not assemble sessions or convert them into structured turns.
For CSV files, use a CSV writer to escape quotes, commas, and line breaks within the transcript column.

Use a unique event `_id` for each completed session. The event ID identifies the event, not the customer.
Use stable event IDs for retries, but do not assume they prevent duplicate records in the data lake.
Read the [XDM ExperienceEvent class reference](/help/xdm/classes/experienceevent.md) for event ID constraints.

Use the actual session completion time, including a timezone, for `timestamp`.
If you only have the last message time, define the event as observed at that time rather than asserting session completion.
Do not substitute file upload time for the event observation time.

### Create a dataset {#raw-text-dataset}

Create the dataset from your saved schema, even when your source file is CSV.

1. Open **[!UICONTROL Datasets]** and select **[!UICONTROL Create dataset]**.
1. Select **[!UICONTROL Create dataset from schema]**.
1. Select your completed transcript schema and confirm that it uses XDM ExperienceEvent.
1. Name the dataset, then select **[!UICONTROL Finish]**.
1. Open **[!UICONTROL Dataset activity]** and confirm the associated schema.
1. Record the **[!UICONTROL Dataset ID]** from **[!UICONTROL Dataset details]** and leave **[!UICONTROL Profile]** off.

Do not select **[!UICONTROL Create dataset from CSV file]**. That option creates an ad hoc schema instead of using your configured schema.
For the full procedure, read [Create a dataset with an existing schema](/help/catalog/datasets/user-guide.md#schema).

### Configure source ingestion {#raw-text-source}

Use a source connector that supports your delivery format.

>[!NOTE]
>
>This procedure uses [!DNL Amazon S3] as an example.
>You can use any cloud storage provider supported by Adobe Experience Platform Sources.
>Choose your preferred provider from the [cloud storage sources](#ingest) and follow its connector procedures.

For the [!DNL Amazon S3] example, follow these steps with the linked connector procedures:

1. Complete the [Amazon S3 prerequisites](/help/sources/connectors/cloud-storage/s3.md) for your Experience Platform infrastructure.
1. [Connect Amazon S3](/help/sources/tutorials/ui/create/cloud-storage/s3.md) using an account authorized to read the intended bucket and folder.
1. Follow the [cloud storage dataflow tutorial](/help/sources/tutorials/ui/dataflow/batch/cloud-storage.md) to select your file or folder.
1. For CSV files, select **[!UICONTROL Delimited]** under **[!UICONTROL Data format]** and choose the matching **[!UICONTROL Delimiter]**.
1. In **[!UICONTROL Dataflow detail]**, select **[!UICONTROL Existing dataset]** and choose your transcript dataset.
1. In **[!UICONTROL Mapping]**, apply the four mappings in the example, then select **[!UICONTROL Validate]** and **[!UICONTROL Preview data]**.
1. In **[!UICONTROL Scheduling]**, configure the recurrence, UTC start time, and applicable **[!UICONTROL Backfill]** setting.
1. In **[!UICONTROL Review]**, confirm the source, dataset, mappings, and schedule, then select **[!UICONTROL Finish]**.

### Verify source ingestion {#raw-text-verification}

Check the source run and stored records before considering the initial load successful.

1. After the scheduled start, inspect the run status and diagnostics using [dataflow monitoring](/help/sources/tutorials/ui/monitor.md).
1. Open your dataset's **[!UICONTROL Dataset activity]** and inspect the batch result.
1. After successful ingestion, select **[!UICONTROL Preview dataset]** and inspect the mapped records.
1. Confirm the expected record count, distinct event IDs, observation timestamps, customer identities, and complete transcript strings.
1. Resolve failed records before continuing delivery.

An enabled dataflow with no runs does not confirm ingestion.
If no run starts, check the UTC schedule, selected source path, backfill setting, and source permissions.
A successful source run does not confirm processing for unstructured data support in [!DNL Real-Time CDP].
Complete the [separate readiness checks](#verify-semantic-enablement).

>[!TAB WhatsApp Business]

>[!AVAILABILITY]
>
>The [!DNL WhatsApp] connector is in closed beta. Contact your Adobe representative to request access.

Use the [WhatsApp connector overview](/help/sources/connectors/marketing-automation/whatsapp.md) and [source connection tutorial](/help/sources/tutorials/ui/create/marketing-automation/whatsapp.md) to configure message delivery.
Complete the business account subscription, webhook verification, and message subscription described in those guides.

The connector creates or reuses the XDM ExperienceEvent schema and creates a dataset and field mappings for each dataflow.
You do not create a replacement schema, select a target dataset, or map fields manually.
Identify the assigned dataset from the dataflow rather than relying only on its display name.

The system applies channel metadata and sets `extensions.adobe_unifiedProfile.semanticProfile.enablement.status` to `READY`.
You do not need to PATCH the dataset to enable unstructured data support in [!DNL Real-Time CDP] initially.
Do not enable its schema or dataset for standard [!DNL Real-Time Customer Profile], or enable its dataset for [!DNL Identity Service].

Send a synthetic test message after completing the webhook setup.
Use [streaming dataflow monitoring](/help/sources/tutorials/ui/monitor-streaming.md) and dataset preview to confirm that the message reached Experience Platform.
If no records arrive, follow the [WhatsApp troubleshooting guidance](/help/sources/connectors/marketing-automation/whatsapp.md#troubleshooting).

Contact Adobe Customer Care to confirm processing for unstructured data support in [!DNL Real-Time CDP] in your organization and sandbox.
Confirm the applicable processing mode.
Provide the organization ID, sandbox, and assigned dataset ID.
Automatic dataset enablement does not replace verifying [conversation availability](#verify-semantic-enablement).

>[!TAB Brand Concierge conversations]

[!DNL Brand Concierge] provisioning creates the schemas and three datasets that capture user prompts, agent responses, and feedback.
Use these system resources rather than creating replacements or applying the standard raw text mappings.

The system applies channel metadata and sets `extensions.adobe_unifiedProfile.semanticProfile.enablement.status` to `READY` on the conversation datasets.
You do not need to PATCH the three datasets to enable unstructured data support in [!DNL Real-Time CDP] initially.
Do not enable their schemas or datasets for standard [!DNL Real-Time Customer Profile], or enable their datasets for [!DNL Identity Service].

Identify all three datasets in your organization and sandbox, and record their dataset IDs.
If a dataset is missing, contact Adobe Customer Care rather than creating a substitute.
Generate a synthetic test conversation and inspect the corresponding records using [dataset activity and preview](/help/catalog/datasets/user-guide.md#view-datasets).
Check enablement metadata for each dataset, then verify [conversation availability](#verify-semantic-enablement).

>[!ENDTABS]

## Verify unstructured data support in Real-Time CDP {#verify-semantic-enablement}

Inspect dataset enablement independently from source ingestion. Use the same organization and sandbox throughout verification.

Before making API requests, read [Getting started with Catalog Service](/help/catalog/api/getting-started.md) for authentication and required headers.
Use your dataset ID in the following [dataset lookup request](/help/catalog/api/look-up-object.md).

```shell
curl -X GET \
  'https://platform.adobe.io/data/foundation/catalog/dataSets/{DATASET_ID}?properties=name,extensions' \
  -H 'Authorization: Bearer {ACCESS_TOKEN}' \
  -H 'x-api-key: {API_KEY}' \
  -H 'x-gw-ims-org-id: {ORG_ID}' \
  -H 'x-sandbox-name: {SANDBOX_NAME}'
```

A successful lookup returns HTTP status 200 and a dataset object keyed by dataset ID.
The following illustrative response shows the enablement status for unstructured data support in [!DNL Real-Time CDP].
Your dataset can contain additional extension metadata.

```json
{
  "{DATASET_ID}": {
    "name": "Example conversation dataset",
    "extensions": {
      "adobe_unifiedProfile": {
        "semanticProfile": {
          "enablement": {
            "status": "READY"
          }
        }
      }
    }
  }
}
```

Confirm that `extensions.adobe_unifiedProfile.semanticProfile.enablement.status` is `READY`.
For [!DNL Brand Concierge], inspect all three datasets.
If the field is missing or not `READY`, provide Adobe Customer Care with the dataset ID and returned status.
Do not modify system metadata to bypass an enablement issue.

Use these separate checks to assess readiness:

| Check | Evidence | What it does not prove |
| --- | --- | --- |
| Source ingestion | Successful source processing and expected records in the target dataset | Enablement for unstructured data support in [!DNL Real-Time CDP] or conversation availability |
| Enablement for unstructured data support in [!DNL Real-Time CDP] | Dataset metadata contains `semanticProfile.enablement.status` set to `READY` | Completed conversation processing or successful signal extraction |
| Conversation availability | Adobe confirms the expected conversation is available for an authorized customer identity | That signals have been configured or extracted |

During beta onboarding, work with Adobe to verify downstream conversation availability after the test ingestion.
Provide the dataset IDs, test event or conversation identifiers, run or batch details, and customer identity namespace.

## Manage conversation ingestion {#manage-conversation-ingestion}

Distinguish source delivery from processing for unstructured data support in [!DNL Real-Time CDP] when requesting changes.
Do not equate a stopped source dataflow with disabled unstructured data support in [!DNL Real-Time CDP] or deleted conversations.

Contact Adobe Customer Care before starting or stopping processing for unstructured data support in [!DNL Real-Time CDP].
Confirm the supported procedure for your organization and sandbox.
Ask how the change affects future records, existing conversations, and signal extraction before applying it.
Do not assume that changing or removing the `READY` value is a supported opt out procedure.

## Configure the profile context

After ingesting unstructured data into Experience Platform, you can configure the profile context to help personalize your conversations. You can configure this profile narrative either using Coworker or using the Experience Platform APIs.

>[!BEGINTABS]

>[!TAB CX Enterprise Coworker]

To begin setup, ask Coworker to create a configuration for unstructured data support in [!DNL Real-Time CDP].

Coworker will guide you through the steps to set up Profile with unstructured data by proceeding through the following steps:

- Coworker will ask "What is your use case"?
- After describing your use case, Coworker will provide a list of relevant attributes, based on the use case
- Once you confirm the attributes look fine, Coworker will guide you through the remaining configuration options. By default, the configuration will have **no** audience descriptions, use **precise** profile narrative, have **no** marketing action labels, and uses the **default** person namespace.
  - If you want to add the audience descriptions to the profile narrative
    - Including the audience description adds context to the profile narrative when the profile qualifies for that audience. Adding audience descriptions does **not** filter which customers receive personalization.
  - The preciseness of the profile narrative
  - The marketing actions
  - The person namespace used

After going through these steps, your Profile with unstructured data context is created.

>[!TAB API calls]

You can set up the Profile with unstructured data context by using the Experience Platform APIs.

Before continuing, read the [getting started guide](/help/profile/api/getting-started.md) for links to related documentation, a guide to reading the sample API calls in this section, and important information regarding required headers that are needed to successfully make calls to any [!DNL Experience Platform] API.

### Get categories {#get-categories}

You'll first need to get the categories for the Profile context. The categories are groupings of profile attributes that are available in your sandbox. 

**API format**

```http
GET /semanticprofile/config/category
```

**Request**

The following request retrieves a list of all the available categories and their attributes within your sandbox.

+++A sample request to retrieve the available categories.

```shell
curl -X GET https://platform.adobe.io/data/core/semanticprofile/config/category \
 -H 'Authorization: Bearer {ACCESS_TOKEN}' \
 -H 'x-gw-ims-org-id: {IMS_ORG}' \
 -H 'x-api-key: {API_KEY}' \
 -H 'x-sandbox-name: {SANDBOX_NAME}'
```

+++


**Response**

A successful response returns HTTP status 200 with a list of the categories available for your organization and sandbox.

+++A sample response that contains a list of the categories and attributes that belong to your organization and sandbox

```json
{
  "requestId": "b2c3d4e5-f6a7-8901-bcde-f23456789012",
  "result": [
    {
      "categories": [
        {
          "name": "Customer Demographics",
          "attributes": [
            "person.name.firstName",
            "person.name.lastName",
            "person.gender",
            "person.maritalStatus"
          ]
        },
        {
          "name": "Contact Information",
          "attributes": [
            "personalEmail.address",
            "mobilePhone.number"
          ]
        }
      ]
    }
  ]
}
```

| Field | Type | Description |
| ----- | ---- | ----------- |
| `requestId` | String | The unique ID for the request. |
| `result` | Array | An array that contains the available categories for your sandbox. |
| `categories.name` | String | The name of the category. |
| `categories.attributes` | Array | An array that contains the list of available attributes within the category. |

+++

### Create a configuration

After getting the available categories for your sandbox, you can create a configuration. The configuration contains the categories and attributes of the profile data, the audiences you want to highlight, the marketing actions, the narrative precision, as well as the namespace.

**API format**

```http
POST /semanticprofile/config/configuration
```

**Request**

The following request creates a Profile with unstructured data configuration, using the Customer Demographics category, including a specified audience, no marketing actions, fuzzy narrative precision, and email namespace.

+++ A sample request to create a profile configuration.

```shell
curl -X POST https://platform.adobe.io/data/core/semanticprofile/config/configuration \
 -H 'Authorization: Bearer {ACCESS_TOKEN}' \
 -H 'Content-Type: application/json' \
 -H 'x-gw-ims-org-id: {IMS_ORG}' \
 -H 'x-api-key: {API_KEY}' \
 -H 'x-sandbox-name: {SANDBOX_NAME}' \
 -d '{
    "data": {
        "name": "CustomerSummary",
        "configurationDetails": {
            "category": [
                {
                    "name": "Customer Demographics",
                    "attributes": [
                        "person.name.firstName",
                        "person.name.lastName"
                    ]
                }
            ],
            "segments": {
                "limit": 1,
                "selection_mode": "inclusion",
                "inclusion": [
                    {
                        "id": "b2cf20ca-5d07-4ef2-b50a-994eb2c11349",
                        "priority": "1"
                    }
                ],
                "exclusion": []
            },
            "marketingActions": [],
            "narrative_precision": "fuzzy",
            "personNamespace": {
                "isPersonNamespaceEnabled": true,
                "code": ["Email"]
            }
        }
    }
 }'

```

| Field | Required | Type | Description |
| ----- | -------- | ---- | ----------- |
| `name` | Yes | String | The name of the configuration. This is used as the key in the Narrative API. |
| `configurationDetails` | Yes | Object | An object that contains details for the configuration, including the categories, audience details, marketing actions, narrative precision, and namespace. |
| `category` | Yes | Array | An array that contains information about the categories that you want your configuration to use. |
| `category.name` | Yes | String | The name of the category you want to use. This **must** match a value from the GET categories API call. |
| `category.attributes` | Yes | Array | An array of attributes that you want to use. These attributes **must** be part of the category you used. |
| `segments` | No | Object | An object that contains the audiences you want to add to the configuration. |
| `segments.limit` | No | Number | The maximum number of audiences you want to add to the configuration. |
| `segments.selection_mode` | No | String | The method which the audiences are chosen. At this time, only `inclusion` is supported. |
| `segments.inclusion` | No | Array | An array that contains the audiences you want to include. The audiences are written as objects that contain both the segment definition ID and the priority, where a lower number means a higher priority (so "1" is the highest priority). |
| `marketingActions` | No | Array | An array that contains the marketing actions you want to apply to the configuration. For more information on marketing actions, read the [marketing actions endpoint guide](/help/data-governance/api/marketing-actions.md). |
| `narrative_precision` | No | String | The level of precision that the configuration narrative will be. Supported values include `precise`, `fuzzy`, and `value_only`. <ul><li>`precise`: Literal values with descriptive content.</li><li>`fuzzy`: Ranges or percentiles.</li><li>`value_only`: Precise values without a range or percentile representation.</li></ul> |
| `personNamespace` | No | Object | An object that contains details of the identity namespace for the configuration. If this field is left blank, the sandbox's default namespace will be used. |
| `personNamespace.isPersonNamespaceEnabled` | No | Boolean | If set to `true`, the namespaces listed in `personNamespace.code` are used. Otherwise, the sandbox's default namespace will be used. |
| `personNamespace.code` | No | Array | An array that lists the identity namespace codes you want the narrative to use. |

+++

**Response**

A successful response returns HTTP status 200 with a unique request ID and the details of your newly created configuration.

+++ A sample response that contains the newly created configuration.

```json
{
    "requestId": "aaaa479b53a61598",
    "result": {
        [
            "CustomerSummary"
        ],
        "configurations": [
            {
                "name": "",
                "configurationDetails": {
                    "category": [
                        {
                            "name": "Customer Demographics",
                            "llm_desc": "",
                            "attributes": [
                                {
                                    "field": "person.name.firstName",
                                    "xdm_desc": "First Name",
                                    "llm_desc": ""
                                },
                                {
                                    "field": "person.name.lastName",
                                    "xdm_desc": "Last Name",
                                    "llm_desc": ""
                                }
                            ]                            
                        }
                    ]
                },
                "segments": {
                    "limit": 1,
                    "selection_mode": "inclusion",
                    "inclusion": [
                        {
                            "id": "b2cf20ca-5d07-4ef2-b50a-994eb2c11349",
                            "priority": "1",
                            "name": "High Value Customers",
                            "description": "Customers with LTV > $500",
                            "totalProfiles": 125000
                        }
                    ],
                    "exclusion": []
                },
                "marketingActions": [],
                "narrative_precision": "fuzzy",
                "personNamespace": {
                    "isPersonNamespaceEnabled": true,
                    "code": [
                        {
                            "code": "Email",
                            "name": "Email"
                        }
                    ]
                }
            }
        ]
    }
}
```

+++

>[!ENDTABS]

Now that the profile context has been created, you can save the configuration against Brand Concierge or any other customer-facing agent.  

### Profile context in Brand Concierge {#profile-context-brand-concierge}

In Brand Concierge, select the concierge you want to apply the profile configuration to.

![Brand Concierge is displayed, showing a list of concierges.](/help/profile/images/unstructured-data/select-concierge.png)

Once you've selected the concierge, go to the **Personalization** tab, choose the previously created configuration, and select **Save** to apply the profile configuration. 

![The personalization tab is displayed in Brand Concierge.](/help/profile/images/unstructured-data/select-configuration.png)

### Profile context with other customer-facing agents {#profile-context-other}

To use profile context with other customer-facing agents, you'll need to use the Experience Platform API to look up the customer's profile context and to retrieve the conversation history. By retrieving both of these values, your agent can properly retrieve the full and relevant context before starting a conversation.

To look up the customer's profile context, you'll need to make a GET request to the `/semanticprofile/lookup/narrative` endpoint while providing the `entityIdNS`, `entityId`, and `configurationName` as query parameters.

+++ Sample request and response to getting the profile narrative

```shell
curl -X GET "https://platform.adobe.io/data/core/semanticprofile/lookup/narrative?entityIdNS=Email&entityId=jane.doe%2B1@example.com&configurationName=CustomerSummary" \
  -H "Authorization: Bearer {ACCESS_TOKEN}" \
  -H "x-api-key: {API_KEY}" \
  -H "x-gw-ims-org-id: {ORG_ID}" \
  -H "x-sandbox-name: {SANDBOX_NAME}"
```

| Query parameter | Description |
| --------------- | ----------- |
| `entityIdNS` | The identity namespace. This must be a namespace that is defined in your sandbox. Possible values include `Email`, `ECID`, and `CRMID`. |
| `entityId` | The identity value within the namespace. You **must** URL encode reserved characters. For example, if the email you're looking up is `john+1@example.com`, this must be written as `john%2B1@example.com`. |
| `configurationName` | The name of the previously created configuration. |

A successful response returns HTTP status 200 with information about the profile context.

```json
{
    "requestId": "7f3a9c8e-4d7b-4a6e-9f2c-1b6e8d4a2c91",
    "narrative": "Jane Doe is a member of the 'High Value Loyalty' audience. Her primary email address is jane.doe+1@example.com."
}
```

| Field | Description |
| ----- | ----------- |
| `requestId` | The unique ID generated for the request. |
| `narrative` | The generated natural language profile summary. |

+++

To look up a customer's previous conversation history, you'll need to make a POST request to the `/semanticprofile/query/v1/profile` endpoint, while providing the `entityIdNS` and `entityId` as query parameters.

+++ Sample request and response

```shell
curl -X POST "https://platform.adobe.io/data/core/semanticprofile/query/v1/profile?entityIdNS=Email&entityId=jane.doe%2B1@example.com" \
 -H 'Authorization: Bearer {ACCESS_TOKEN}' \
 -H 'Content-Type: application/json' \
 -H 'x-gw-ims-org-id: {IMS_ORG}' \
 -H 'x-api-key: {API_KEY}' \
 -H 'x-sandbox-name: {SANDBOX_NAME}' \
 -d '{
    "conversations": {}
 }'
```

| Query parameter | Description |
| --------------- | ----------- |
| `entityIdNS` | The identity namespace. This must be a namespace that is defined in your sandbox. Possible values include `Email`, `ECID`, and `CRMID`. |
| `entityId` | The identity value within the namespace. You **must** URL encode reserved characters. |

| Request field | Type | Description |
| ------------- | -------- | ---- |
| `conversations` | Object | An object that determines you want to return information about the conversations. By leaving it as an empty object, you automatically will receive information about the interactions, metadata, and signals.  |

A sample response returns HTTP status 200 with information about the conversations for the requested entity.

```json
{
    "conversations": {
        "items": [{
            "conversation_id": "conv-001",
            "channel": "web-chat",
            "created_at": "2026-05-02T14:03:11Z",
            "last_active_at": "2026-05-02T14:21:55Z",
            "participants": [{ 
                "identity_map": { 
                    "Email": [{ 
                        "id": "jane.doe+1@example.com", 
                        "primary": true
                    }] 
                }, 
                "role": "customer", 
                "is_author": true 
            }],
            "interactions": [{
                "interaction_id": "int-001",
                "timestamp": "2026-05-02T14:03:11Z",
                "contents": [{ 
                    "content_value": "Hi, I'd like to upgrade my plan.", 
                    "content_type": "TEXT" 
                }]
            }]
        }],
    "has_more": true,
    "page_token": "eyJjdXJzb3IiOi…"
  }
}
```

+++

After getting both the narrative and conversations, you can feed this information to your third-party AI agents. As a result, the AI agent will have information about who the customer is as well as information about what the customer discussed.

## Configure signals to extract data {#configure-signals}

Once you configure the profile context, you can now configure signals to extract data from your unstructured data.

You can begin this process by going to Coworker and asking "Let me extract signals from conversations". Coworker then asks what type of signals you want to detect from the conversations.

![The "What to detect" is displayed within Coworker.](/help/profile/images/unstructured-data/what-to-detect.png)

Next, Coworker asks what type of brand or business these conversations are part of.

![Coworker asks the user about brand or context for the signal.](/help/profile/images/unstructured-data/type-of-business.png)

Finally, Coworker asks you if you want to create a new signal group or if you want to add to an existing signal group.

![Coworker asks if you want to create a new signal or update an existing signal.](/help/profile/images/unstructured-data/new-or-existing-signal.png)

You can then confirm if the above steps look accurate, and if you want to proceed with the signal creation.

![Coworker asks if you want to confirm if the steps look accurate.](/help/profile/images/unstructured-data/proceed-with-signal-creation.png)

The signal creation begins. Coworker then creates a signal that  automatically gets added to Experience Platform.

![Coworker lists what you need to copy and paste to insert the signal.](/help/profile/images/unstructured-data/signal-criteria.png)

After the signal is created, you can add the signal to an audience using Audience Builder. The signals appear as Experience Events.

![The location to add a signal for Profile with unstructured data is displayed within Audience Builder.](/help/profile/images/unstructured-data/add-semantic-signal.png)

For more information on using Audience Builder, read the [Audience Builder documentation](/help/segmentation/ui/audience-builder.md).

Once you've created an audience with a signal, you can extract profiles that use this signal. Detected signals are experience events, with the event type of `semantic.signalDetected`. 

![The extracted signal for the profile is displayed.](/help/profile/images/unstructured-data/extracted-signal.png)

## Frequently asked questions {#faq}

The following section lists frequently asked questions related to profiles with unstructured data.

### Are profiles with unstructured data separate from a normal customer profile?

+++ Answer

No. Profile unstructured data **extends** Real-Time Customer Profile. As a result, you can use your existing profile foundational data in addition to the unstructured data. This does **not** replace the existing Real-Time Customer Profile.

+++

### What is the profile context/profile narrative?

+++ Answer

The profile context (profile narrative) is the consolidated information provided to an AI agent to improve an interaction. The context can combine the following data:

- Profile attributes
- Audience membership
- Behavioral history
- Browsing activity
- Previous conversations

+++

### What is a signal?

+++ Answer

A signal is a structured, activation-ready representation of meaning that is detected within an unstructured interaction. Examples of signals include the following:

- Product interest
- Cancellation intent
- A stated preference
- A life event
- A negative experience
- An industry
- A buyer role

Signals can either be defined by marketers or created by the system by analyzing individual signals discovered within the data.

+++

### How does a signal differ from the raw conversation?

+++ Answer

A signal represents a defined business concept that can be stored with profile-related event data, while the raw conversation is the unstructured source data.

+++

### Does Profile with unstructured data only support Brand Concierge?

+++ Answer

No. Profile with unstructured data supports Adobe, customer-built, and third-party customer-facing agents. 

+++

### What data sources can I use?

+++ Answer

The following sources are supported:

- Brand Concierge and non-Brand Concierge conversations
- WhatsApp conversations
- Search queries
- Call-center transcripts
- Chat logs
- Surveys
- Webinar and sales-call transcripts
- Other text-based interactions

+++
