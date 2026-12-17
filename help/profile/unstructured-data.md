---
title: Real-Time Customer Profile with Unstructured Data
description: Learn how to use Real-Time Customer Profile with unstructured data, which lets you have access to unprocessed data. This lets you better personalize conversations since the customer context can be shared across multiple platforms.
---

# Personalize customer conversations and activate customer intent using Real-Time Customer Profile with unstructured data

>[!AVAILABILITY]
>
>This feature is currently in **beta**. The functionality and documentation are subject to change. To participate in this beta, contact Adobe Customer Care or your account representative.

In Adobe Experience Platform, you can consolidate your customer data into a unified view by combining data from multiple channels with Real-Time Customer Profile. Real-Time Customer Profile with unstructured data extends existing customer profiles with conversational and other text-based customer data.

Use configured profile context and conversation history to personalize customer conversations through your agents. Define signals for audience qualification and downstream personalization.

## Understanding Profile with unstructured data {#understanding}

Use Real-Time Customer Profile to combine structured data from online channels, offline interactions, customer relationship management systems, and other sources. The resulting unified view records customer interactions and their timestamps. However, this structured data does not capture content from conversations, transcripts, or other unstructured sources, such as PDFs and images.

Use Profile with unstructured data to enrich customer context with conversations and other text data. Extract signals from this data to personalize interactions across supported agents and channels.

Use Profile with unstructured data to:

- **Understand customer intent**: Enrich customer profiles with conversations, messages, search queries, call transcripts, surveys, and other text interactions.
- **Personalize conversations**: Use profile attributes, audience membership, and conversation history with [!DNL Brand Concierge] and other agents to personalize conversations consistently across agents, sessions, devices, and channels.
- **Activate intent in real time**: Extract signals you define from conversations and activate them through audiences, journeys, and personalization across Experience Platform, including [!DNL Adobe Journey Optimizer] and [!DNL Adobe Target].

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

### Sample flow {#sample-flow}

Suppose you sell clothing and outdoor apparel.

Amira signs in to your website and asks a conversational AI agent for workout clothing recommendations. Use Profile with unstructured data to share their configured customer context with the agent. This context includes their Gold loyalty tier, activewear preferences, and interest in outdoor sports.

Amira tells the agent, "I am training for a half marathon, and mornings are freezing and windy. I need something that keeps me warm without overheating". The agent combines these needs with their existing preferences to recommend a lightweight running jacket that blocks wind.

You define an *Outdoor performance* intent signal to detect these needs in conversations. Use this signal to qualify Amira for your *Outdoor Performance Intent* audience.

Use the *Outdoor Performance Intent* audience to show Amira an offer for cold weather training when they return. With the appropriate audience and journey configured, you can also send a personalized email through [!DNL Adobe Journey Optimizer]. Include relevant running apparel and an offer for Gold members to earn double points.

## Beta prerequisites {#prerequisites}

To use Profile with unstructured data, you **must** meet the following prerequisites:

- Already an existing Real-Time CDP or Adobe Journey Optimizer user
- Do **not** have the Healthcare Shield add-on

If you fulfill all of these prerequisites, contact Adobe Customer Care for more information on requesting enablement for Profile with unstructured data.

## Requirements {#requirements}

Before setting up Profile with unstructured data, complete these prerequisites in the organization and sandbox you intend to use:

- Enable [Identity Graph Linking Rules](/help/identity-service/identity-graph-linking-rules/overview.md).
- Confirm that your sandbox contains at least one profile.
- For ingestion setup, obtain the **[!UICONTROL Manage Schemas]**, **[!UICONTROL Manage Datasets]**, and **[!UICONTROL Manage Sources]** [permissions](/help/access-control/home.md#permissions).

## Ingest unstructured data {#ingest}

Choose the instructions for the data you want to ingest. Use the [sources catalog](/help/sources/home.md#sources-catalog) to find applicable source connectors.

>[!IMPORTANT]
>
>- Do not enable any unstructured data schemas or datasets for standard Real-Time Customer Profile.
>- Do not enable the unstructured data datasets for Identity Service.
>- Define a primary identity without enabling these schemas or datasets for either service.
>- Enablement for unstructured data support in Real-Time CDP is separate from the standard **[!UICONTROL Profile]** control.

Distinguish the type of unstructured data from its source category and source connector. Source categories correspond to categories in the **[!UICONTROL Sources]** workspace.

| Unstructured data type | Typical source category | Source connector or application | Instructions |
| --- | --- | --- | --- |
| Conversations with a brand's agent | Adobe applications | [!DNL Brand Concierge] | [Brand Concierge conversations](#brand-concierge-ingestion) |
| Messaging conversations | Marketing automation | [!DNL WhatsApp Business] | [WhatsApp Business](#whatsapp-ingestion) |
| Surveys, completed call transcripts, and other freeform text | Cloud storage or database | A connector compatible with your delivery format, such as [!DNL Amazon S3] | [Standard raw text](#raw-text-ingestion) |
| Site search queries | Confirm the applicable source category with Adobe | Confirm the supported delivery method with Adobe | [Site search](#site-search-ingestion) |

For completed conversations exported from an external chat agent, follow the standard raw text instructions. These instructions do not describe ingestion of individual conversation turns from external agents.

Your datasets need unstructured data support enabled in Real-Time CDP to be eligible for conversation storage and signal extraction. Dataset enablement alone does not confirm that your conversations have been processed.

| Configuration | Resources you configure | Resources created by the system | Enablement for unstructured data support in Real-Time CDP |
| --- | --- | --- | --- |
| Standard raw text | Schema, dataset, source connection, and field mappings | Resources provisioned by your selected source connector | Enable your dataset through the API. Contact Adobe Customer Care for the beta procedure. |
| [!DNL WhatsApp Business] | Source account, dataflow, and webhook configuration | Schema, dataset, and field mappings | The system sets `semanticProfile.enablement.status` to `READY`. |
| [!DNL Brand Concierge] conversations | [!DNL Brand Concierge] setup | Schemas and datasets for prompts, responses, and feedback | The system sets `semanticProfile.enablement.status` to `READY`. |

>[!BEGINTABS]

>[!TAB Standard raw text]

### Ingest standard raw text {#raw-text-ingestion}

Use these instructions for surveys, completed call transcripts, exported conversations, and other freeform text with a customer identity. Provide each completed transcript as a string. This format does not separately capture agent responses, customer responses, or feedback as conversation events.

### Create a schema {#raw-text-schema}

Create an XDM ExperienceEvent schema with the standard **[!UICONTROL Unstructured Content Details]** field group. Follow the [schema creation tutorial](/help/xdm/tutorials/create-schema-ui.md), with these requirements:

1. Select the **[!UICONTROL Experience Event]** class when creating the schema.
1. Add **[!UICONTROL Unstructured Content Details]** from the standard field groups.
1. Confirm that `unstructuredContent.identity` and `unstructuredContent.rawText` are strings.
1. Define a primary identity using an [identity field](/help/xdm/ui/fields/identity.md) or `identityMap` with `primary` set to `true`.
1. Save the schema without enabling **[!UICONTROL Profile]**.

To configure the identity field for the example in this guide:

1. Select `unstructuredContent.identity`.
1. Select **[!UICONTROL Identity]** in **[!UICONTROL Field properties]**.
1. Select **[!UICONTROL Email]** for **[!UICONTROL Identity namespace]**.
1. Select **[!UICONTROL Primary identity]**.
1. Select **[!UICONTROL Apply]**.
1. Save the schema.

### Create a dataset {#raw-text-dataset}

Use the following steps to create your dataset.

1. Open **[!UICONTROL Datasets]** and select **[!UICONTROL Create dataset]**.
1. Select **[!UICONTROL Create dataset from schema]**.
1. Select your completed transcript schema and confirm that it uses XDM ExperienceEvent.
1. Name the dataset, then select **[!UICONTROL Finish]**.
1. Open **[!UICONTROL Dataset activity]** and confirm the associated schema.
1. Record the **[!UICONTROL Dataset ID]** from **[!UICONTROL Dataset details]** and leave **[!UICONTROL Profile]** off.

Do not select **[!UICONTROL Create dataset from CSV file]**. That option creates an ad hoc schema instead of using your configured schema.

For the full procedure, read [Create a dataset with an existing schema](/help/catalog/datasets/user-guide.md#schema).

### Enable unstructured data support {#raw-text-enablement}

After creating your dataset, enable unstructured data support through the API before configuring source ingestion.

During beta onboarding, contact Adobe Customer Care for the enablement API request and parameters for your organization and sandbox. You can optionally provide channel information as part of the enablement request.

Do not use the standard **[!UICONTROL Profile]** control to enable unstructured data support.

After enabling your dataset, [verify dataset enablement](#verify-dataset-enablement) before configuring source ingestion.

### Configure source ingestion {#raw-text-source}

Use a source connector that supports your delivery format.

>[!NOTE]
>
>- This procedure uses [!DNL Amazon S3] as an example.
>- For other cloud storage or database sources, follow the connector procedures in the [sources catalog](/help/sources/home.md#sources-catalog).

For the [!DNL Amazon S3] example, follow these steps with the linked connector procedures:

1. Complete the [Amazon S3 prerequisites](/help/sources/connectors/cloud-storage/s3.md) for your Experience Platform infrastructure.
1. [Connect Amazon S3](/help/sources/tutorials/ui/create/cloud-storage/s3.md) using an account authorized to read the intended bucket and folder.
1. Follow the [cloud storage dataflow tutorial](/help/sources/tutorials/ui/dataflow/batch/cloud-storage.md) to select your file or folder.
1. For CSV files, select **[!UICONTROL Delimited]** under **[!UICONTROL Data format]** and choose the matching **[!UICONTROL Delimiter]**.
1. In **[!UICONTROL Dataflow detail]**, select **[!UICONTROL Existing dataset]** and choose your transcript dataset.
1. In **[!UICONTROL Mapping]**, apply the [example field mappings](#raw-text-records), then select **[!UICONTROL Validate]** and **[!UICONTROL Preview data]**.
1. In **[!UICONTROL Scheduling]**, configure the recurrence, UTC start time, and applicable **[!UICONTROL Backfill]** setting.
1. In **[!UICONTROL Review]**, confirm the source, dataset, mappings, and schedule, then select **[!UICONTROL Finish]**.

### Example transcript record {#raw-text-records}

The following example maps four source columns to the required event and transcript fields.

| Source column | Example value | Target XDM field |
| --- | --- | --- |
| `session_id` | `chat-session-001` | `_id` |
| `session_end_time` | `2026-10-29T18:03:00Z` | `timestamp` |
| `email` | `amina@example.com` | `unstructuredContent.identity` |
| `transcript` | Complete transcript as a string | `unstructuredContent.rawText` |

This synthetic record contains one exchange for readability. The `rawText` value is a string containing serialized messages.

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

### Verify source ingestion {#raw-text-verification}

Check the source run and stored records before considering the initial load successful.

1. After the scheduled start, inspect the run status and diagnostics using [dataflow monitoring](/help/sources/tutorials/ui/monitor.md).
1. Open your dataset's **[!UICONTROL Dataset activity]** and inspect the batch result.
1. After successful ingestion, select **[!UICONTROL Preview dataset]** and inspect the mapped records.
1. Confirm the expected record count, distinct event IDs, observation timestamps, customer identities, and complete transcript strings.
1. Resolve failed records before continuing delivery.

If no run starts, check the UTC schedule, selected source path, backfill setting, and source permissions.

After verifying source ingestion, separately check [conversation availability](#verify-conversation-availability).

>[!TAB WhatsApp Business]

### Ingest WhatsApp messages {#whatsapp-ingestion}

Use the [!DNL WhatsApp Business] source connector to ingest messaging conversations.

>[!AVAILABILITY]
>
>The [!DNL WhatsApp] connector is in closed beta. Contact your Adobe representative to request access.

To configure message delivery, follow the [WhatsApp connector overview](/help/sources/connectors/marketing-automation/whatsapp.md) and [source connection tutorial](/help/sources/tutorials/ui/create/marketing-automation/whatsapp.md). Complete the business account subscription, webhook verification, and message subscription described in those guides.

The connector creates or reuses an XDM ExperienceEvent schema. For each dataflow, it creates a dataset and field mappings. You do not need to create a replacement schema, select a target dataset, or map fields manually. Identify the assigned dataset from your dataflow rather than relying only on its display name.

The system applies channel metadata and sets `extensions.adobe_unifiedProfile.semanticProfile.enablement.status` to `READY`. During initial setup, you do not need to send a PATCH request to enable unstructured data support in Real-Time CDP.

Do not enable the schema or dataset for standard Real-Time Customer Profile. Do not enable the dataset for Identity Service.

After the system creates your dataset, [verify dataset enablement](#verify-dataset-enablement). Automatic enablement does not confirm that messages have been ingested or processed.

### Verify WhatsApp ingestion {#whatsapp-verification}

Check message delivery separately from dataset enablement.

After completing the webhook setup, send a synthetic test message. Use [streaming dataflow monitoring](/help/sources/tutorials/ui/monitor-streaming.md) and dataset preview to confirm that the message reached Experience Platform. If no records arrive, follow the [WhatsApp troubleshooting guidance](/help/sources/connectors/marketing-automation/whatsapp.md#troubleshooting).

Contact Adobe Customer Care to confirm conversation processing and the applicable processing mode for unstructured data support in Real-Time CDP. Provide your organization ID, sandbox, and assigned dataset ID. Even though dataset enablement is automatic, you must separately verify [conversation availability](#verify-conversation-availability).

>[!TAB Brand Concierge conversations]

### Ingest Brand Concierge conversations {#brand-concierge-ingestion}

Use these instructions for conversations with [!DNL Brand Concierge]. They do not describe integration with other conversational agents.

[!DNL Brand Concierge] provisioning creates the schemas and three datasets for user prompts, agent responses, and feedback. Use these resources rather than creating replacements or applying the standard raw text mappings.

The system applies channel metadata and sets `extensions.adobe_unifiedProfile.semanticProfile.enablement.status` to `READY` on the conversation datasets. During initial setup, you do not need to send PATCH requests to enable unstructured data support in Real-Time CDP.

Do not enable the schemas or datasets for standard Real-Time Customer Profile. Do not enable the datasets for Identity Service.

Identify all three datasets in your organization and sandbox, and record their dataset IDs. If a dataset is missing, contact Adobe Customer Care rather than creating a replacement.

After provisioning, [verify dataset enablement](#verify-dataset-enablement) for all three datasets before testing conversation ingestion.

### Verify Brand Concierge ingestion {#brand-concierge-verification}

Check conversation records separately from dataset enablement.

Generate a synthetic test conversation and inspect the corresponding records using [dataset activity and preview](/help/catalog/datasets/user-guide.md#view-datasets). Then separately verify [conversation availability](#verify-conversation-availability).

>[!TAB Site search]

### Ingest site search queries {#site-search-ingestion}

Prepare to ingest queries that customers enter when searching your website.

>[!NOTE]
>
>Before configuring site search ingestion, contact Adobe Customer Care to confirm the required field group, mappings, and supported delivery method. Also confirm the dataset enablement procedure. Do not assume that the standard raw text configuration applies to site search queries.

Do not enable the unstructured data schema or dataset for standard Real-Time Customer Profile or the dataset for Identity Service.

### Verify site search ingestion {#site-search-verification}

After following the confirmed ingestion procedure, inspect the target dataset using [dataset activity and preview](/help/catalog/datasets/user-guide.md#view-datasets). Check that your test query and its customer identity reached the dataset. Verify [dataset enablement](#verify-dataset-enablement) separately, using the metadata confirmed for your site search configuration.

Work with Adobe to confirm that the ingested queries are available for downstream use. Successful source ingestion alone does not prove that processing is complete.

>[!ENDTABS]

## Enable unstructured data support {#verify-semantic-enablement}

For standard raw text, obtain the enablement API procedure from Adobe Customer Care as described in [Enable unstructured data support](#raw-text-enablement). For [!DNL WhatsApp Business] and [!DNL Brand Concierge], the system enables the datasets during setup. Confirm the enablement procedure for site search with Adobe before configuring ingestion.

After enablement, check the dataset status using the following request. Keep this check separate from source ingestion and downstream processing.

### Verify dataset enablement {#verify-dataset-enablement}

Verify dataset enablement separately from source ingestion, using the same organization and sandbox throughout verification. Before making API requests, review [Getting started with Catalog Service](/help/catalog/api/getting-started.md) for authentication requirements and required headers. Then use your dataset ID in the following [dataset lookup request](/help/catalog/api/look-up-object.md).

```shell
curl -X GET \
  'https://platform.adobe.io/data/foundation/catalog/dataSets/{DATASET_ID}?properties=name,extensions' \
  -H 'Authorization: Bearer {ACCESS_TOKEN}' \
  -H 'x-api-key: {API_KEY}' \
  -H 'x-gw-ims-org-id: {ORG_ID}' \
  -H 'x-sandbox-name: {SANDBOX_NAME}'
```

A successful lookup returns HTTP status 200 and a dataset object keyed by dataset ID.

The following illustrative response shows the enablement status for unstructured data support in Real-Time CDP. Your dataset can contain additional extension metadata.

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

Confirm that `extensions.adobe_unifiedProfile.semanticProfile.enablement.status` is `READY` for your dataset, checking all three datasets if you use [!DNL Brand Concierge]. If the field is missing or has a different value, contact Adobe Customer Care with the dataset ID. Include the returned status, or indicate that the field is missing. Do not modify system metadata to bypass an enablement issue.

## Verify conversation availability {#verify-conversation-availability}

After verifying dataset enablement and source ingestion, check that your conversations are available for downstream use.

Use these separate checks to assess readiness:

| Check | Evidence | What it does not prove |
| --- | --- | --- |
| Source ingestion | Successful source processing and expected records in the target dataset | Enablement for unstructured data support in Real-Time CDP or conversation availability |
| Enablement for unstructured data support in Real-Time CDP | Dataset metadata contains `semanticProfile.enablement.status` set to `READY` | Completed conversation processing or successful signal extraction |
| Conversation availability | Adobe confirms the expected conversation is available for an authorized customer identity | That signals have been configured or extracted |

During beta onboarding, work with Adobe after your test ingestion to verify that the conversations are available for downstream use. To support verification, provide the dataset IDs, test event or conversation identifiers, run or batch details, and customer identity namespace.

## Manage conversation ingestion {#manage-conversation-ingestion}

Treat source delivery and conversation processing in Real-Time CDP as separate operations when requesting changes. A stopped source dataflow does not confirm that unstructured data support is disabled or that existing conversations are deleted.

Before starting or stopping conversation processing, contact Adobe Customer Care to confirm the supported procedure for your organization and sandbox. Ask how the change affects future records, existing conversations, and signal extraction before you apply it. Do not assume that changing or removing the `READY` status is a supported way to disable unstructured data support.

## Use profile context {#profile-context}

After ingesting unstructured data, configure profile context and retrieve it for your customer conversations.

### Configure profile context {#configure-profile-context}

Use [!DNL Coworker] or the Experience Platform APIs to configure profile context.

To create or retrieve a profile context configuration, obtain the following [permissions](/help/access-control/home.md#permissions). Use the organization and sandbox intended for your configuration.

| Resource | Required permission |
| --- | --- |
| [!UICONTROL Data Modeling] | [!UICONTROL View Schemas] |
| [!UICONTROL Profile Management] | [!UICONTROL View Segments] |
| [!UICONTROL Sandbox Administration] | [!UICONTROL View Sandboxes] |
| [!UICONTROL Profile Management] | [!UICONTROL View Profiles] |

Without **[!UICONTROL View Sandboxes]**, configuration API requests can fail.

>[!BEGINTABS]

>[!TAB CX Enterprise Coworker]

To begin setup, ask [!DNL Coworker] to create a configuration for unstructured data support in Real-Time CDP.

Follow the prompts to configure your profile context:

1. Describe your use case when prompted.
1. Review and confirm the profile attributes recommended for your use case.
1. Review and adjust the remaining configuration options as needed.

The configuration uses these defaults:

| Configuration option | Default |
| --- | --- |
| Audience descriptions in the profile narrative | Not included |
| Profile narrative precision | Precise |
| Marketing action labels | None |
| Person namespace | Default |

Include audience descriptions to add context to the profile narrative when a profile qualifies for an audience. Audience descriptions do not filter which customers receive personalization.

After you complete these steps, [!DNL Coworker] creates your profile context.

>[!TAB API calls]

You can set up the Profile with unstructured data context by using the Experience Platform APIs.

Before continuing, read the [getting started guide](/help/profile/api/getting-started.md) for links to related documentation, a guide to reading the sample API calls in this section, and important information regarding required headers that are needed to successfully make calls to any [!DNL Experience Platform] API.

#### Get categories {#get-categories}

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

#### Create a configuration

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

### Retrieve profile context {#retrieve-profile-context}

Use your configuration with [!DNL Brand Concierge] or retrieve context through the API for other agents.

#### Brand Concierge context {#profile-context-brand-concierge}

In [!DNL Brand Concierge], apply your profile configuration to the concierge you want to personalize.

1. Select the concierge you want to apply the profile configuration to.

   ![Brand Concierge displays a list of concierges.](/help/profile/images/unstructured-data/select-concierge.png)

1. Go to the **[!UICONTROL Personalization]** tab, choose your configuration, and select **[!UICONTROL Save]**.

   ![The Personalization tab displays the profile configuration in Brand Concierge.](/help/profile/images/unstructured-data/select-configuration.png)

#### Context for other agents {#profile-context-other}

Use the Experience Platform APIs to retrieve the customer's profile narrative and conversation history before starting a conversation.

##### Retrieve the profile narrative {#retrieve-profile-narrative}

Make a GET request to `/semanticprofile/lookup/narrative` with the `entityIdNS`, `entityId`, and `configurationName` query parameters.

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

##### Retrieve conversation history {#retrieve-conversation-history}

Make a POST request to `/semanticprofile/query/v1/profile` with the `entityIdNS` and `entityId` query parameters.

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

## Configure signals {#configure-signals}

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
