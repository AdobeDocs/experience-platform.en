---
title: Configure bot detection for datastreams
description: Learn how to configure bot detection for datastreams, to differentiate human and nonhuman traffic.
exl-id: 6b221d97-0145-4d3e-a32d-746d72534add
TQID: 'https://experienceleague.adobe.com/ISjGdLgu5D3dK-B82aBqEbbs4VTT3M-OHlLfCwqBn8M'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: dc5cf79d-43c4-4731-bffa-1df5d7549cb1
    internal-label: Acrobat Sign
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
feature_v2:
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
  - id: e08599ea-8888-4294-ba74-3ba0a7762a46
    internal-label: Data collection tags
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
  - id: ca3d6bf4-a4af-4944-936b-8de1eb09f149
    internal-label: Datastreams
subfeature_v2:
  - id: f1f1a2d4-0976-4881-b091-c2bb8de7ffac
    internal-label: Events
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
---
# Configure bot detection for datastreams {#bot-detection}

Nonhuman traffic from automated programs, web scrapers, spiders, and scripted scanners can make it difficult to identify events from human visitors. This type of traffic can negatively affect important business metrics, leading to incorrect traffic reporting.

Bot detection evaluates requests that the [Web SDK](/help/collection/js/js-overview.md), [Mobile SDK](https://developer.adobe.com/client-sdks/home/), and [Edge Network API](https://developer.adobe.com/data-collection-apis/docs/api/) send to the [!DNL Edge Network], and adds a [bot score](#bot-score) to the event. Adobe solutions and your own downstream processes can use this score to separate bot traffic from human traffic.

You can use any combination of the following detection methods on each datastream:

| Detection method | What it identifies |
| --- | --- |
| [IAB/ABC International Spiders and Bots List](#iab-list) | Known spiders and bots that identify themselves, such as search engine crawlers and monitoring tools. |
| [Signal-based detection](#signal-based) [!BADGE Beta]{type=Informative} | Automated traffic that doesn't identify itself as a bot. |
| [Bot detection rules](#rules) | Traffic that matches IP addresses and request headers that you specify. Each rule classifies matching traffic as either bot or not bot. |

>[!IMPORTANT]
>
>Bot detection does not drop any requests. It only adds the bot score to the event, then forwards the event to the [services configured on your datastream](/help/datastreams/configure.md).

You can act on the bot score in the following ways:

* **Quarantine or discard bot traffic at the datastream**: Use [dynamic datastream configuration](/help/datastreams/dynamic-configurations/use-cases.md#uc4) rules to route bot-scored events to a separate dataset or stop them from reaching specific services.
* **[!DNL Adobe Analytics]**: Analytics has its own [bot rules](https://experienceleague.adobe.com/en/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/bot-removal/bot-rules), and Analytics data sent through the [!DNL Edge Network] goes through both datastream bot detection and Analytics bot rules. Analytics bot rules don't use the bot score, but you can map the score to an eVar and use it in segments. See [Use the Edge Network bot score](https://experienceleague.adobe.com/en/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/bot-removal/bot-removal#edge-bot-score).
* **[!DNL Customer Journey Analytics]**: Segment on the bot score directly, including across an entire data view. See [Settings (segments)](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-dataviews/create-dataview#segment-settings).

## Prerequisites and considerations {#prerequisites}

* Bot detection requires the **[!UICONTROL Bot Detection Information]** field group in your schema. See the [[!UICONTROL Bot Detection Information] field group](/help/xdm/field-groups/event/bot-detection-information.md) reference and learn how to [add field groups to a schema](/help/xdm/ui/resources/schemas.md#add-field-groups).
* Bot detection applies only to unauthenticated requests sent to `edge.adobedc.net`. Authenticated requests sent to `server.adobedc.net` are not evaluated, because authenticated traffic is considered trustworthy.
* Changes to bot detection settings can take up to 15 minutes to propagate across the [!DNL Edge Network] after you save them.

## Configure bot detection {#configure}

Bot detection is configured separately for each datastream. If you don't have a datastream yet, see [create and configure a datastream](/help/datastreams/configure.md).

1. Go to the datastreams list and select the datastream that you want to configure.

    ![Datastreams user interface showing the list of datastreams.](assets/bot-detection/datastream-list.png)

2. Select **[!UICONTROL Bot Detection]** in the right rail.

    ![Bot detection option highlighted in the datastreams user interface.](assets/bot-detection/bot-detection.png)

3. On the **[!UICONTROL Bot Detection Rules]** page, configure any combination of the [IAB/ABC list](#iab-list), [signal-based detection](#signal-based), and [bot detection rules](#rules), as described in the following sections.

    ![The Bot Detection Rules page in the datastreams user interface.](assets/bot-detection/bot-detection-page.png)

4. Select **[!UICONTROL Save]**.

### Use the IAB/ABC International Spiders and Bots List {#iab-list}

>[!CONTEXTUALHELP]
>id="platform_datastreams_bots_iab"
>title="IAB/ABC list"
>abstract="The IAB/ABC International Spiders and Bots List is a third-party, industry-standard list of internet spiders and bots. It helps you identify automated traffic such as search engine crawlers, monitoring tools, and other nonhuman traffic that you might want to omit from reporting."
>additional-url="https://www.iab.com/guidelines/iab-abc-international-spiders-bots-list/" text="IAB/ABC International Spiders and Bots List"

The [IAB/ABC International Spiders and Bots List](https://www.iab.com/guidelines/iab-abc-international-spiders-bots-list/) is a third-party, industry-standard list of internet spiders and bots. This list helps you identify automated traffic such as search engine crawlers, monitoring tools, and other nonhuman traffic that you may not want to include in your analytics counts.

To use this list, turn on **[!UICONTROL Use IAB/ABC International Spiders and Bots List for bot detection]**. Any event that matches the IAB/ABC list receives a [bot score](#bot-score) of `1`.

### Use signal-based detection {#signal-based}

>[!CONTEXTUALHELP]
>id="platform_datastreams_bots_signal"
>title="Signal-based detection"
>abstract="Signal-based detection flags automated traffic that doesn't identify itself as a bot. It evaluates a range of technical characteristics in each request, such as browser and network fingerprints, and applies a weighted scoring model to flag traffic that behaves like a bot. Unlike the IAB/ABC list, which matches known bots by their user agent, signal-based detection can catch bots that disguise themselves as ordinary visitors."

>[!AVAILABILITY]
>
>Signal-based detection is currently in limited beta and might not be available to your organization. The functionality and documentation are subject to change.

Signal-based detection identifies automated traffic that doesn't identify itself as a bot. Rather than matching requests against a list of known bots, it weighs evidence from several independent categories to produce a [bot score](#bot-score):

* **User agent analysis**: Evidence from the identity strings and device characteristics that the client declares.
* **Protocol analysis**: Evidence from network protocol characteristics of the connection, compared against patterns observed across broader traffic.
* **IP analysis**: Evidence from the network origin of the request, such as whether it comes from hosting or infrastructure providers.
* **Declared automation**: Evidence from traffic that identifies itself as automated, such as tools, crawlers, and automation frameworks.

Adobe expects to add more categories as detection evolves.

To use signal-based detection, turn on **[!UICONTROL Use signal-based detection to identify bots that don't self-declare]**.

### Create bot detection rules {#rules}

Bot detection rules let you classify traffic based on IP addresses and request headers that you specify. Each rule has two parts:

* **Conditions groups**: The criteria that a request must meet. Each group evaluates either the IP address of the request or a single request header.
* **Classification**: How to classify matching traffic. Select **[!UICONTROL Bot]** to flag matching traffic as bot traffic, or **[!UICONTROL Not Bot]** to create an exception for legitimate traffic that would otherwise be classified as bot traffic.

![A bot detection rule with an IP condition group and a sec-ch-ua header condition group joined by And, followed by a Then section that classifies matching traffic as Bot.](assets/bot-detection/bot-rule.png)

Bot detection rules run before the IAB/ABC list and signal-based detection. See [Evaluation order](#evaluation-order).

To create a rule:

1. Select **[!UICONTROL Add new rule]**, then type a name for the rule.
2. Select **[!UICONTROL Add conditions group]**, then select the type of condition to add:
    * **IP address**: Under **[!UICONTROL IP condition]**, select **[!UICONTROL Add new IP condition]**. Select **[!UICONTROL IP Address]** and type a single IP address, or select **[!UICONTROL IP Range]** and type the first and last addresses of the range. To add more IP conditions to the group, select **[!UICONTROL Add new IP condition]** again.
    * **Request header**: Under **[!UICONTROL Header condition]**, select a [supported header](#headers). Select whether the header must match **[!UICONTROL All]** or **[!UICONTROL Any]** of the conditions in the group. Then select **[!UICONTROL Starts With]**, **[!UICONTROL Contains]**, or **[!UICONTROL Does Not Contain]**, and type the value to match. To add more conditions for the same header, select the corresponding add option, such as **[!UICONTROL Add new referer condition]**.
3. Optionally, repeat the previous step to add more conditions groups to the rule.
4. In the **[!UICONTROL Then]** section, set **[!UICONTROL Classify matching traffic as]** to **[!UICONTROL Bot]** or **[!UICONTROL Not Bot]**.

#### How conditions are evaluated {#logic}

| Scope | Logic |
| --- | --- |
| IP conditions in a group | The request must match **any** IP condition (logical OR). |
| Header conditions in a group | The request must match **all** conditions (logical AND) or **any** condition (logical OR), depending on your selection. |
| Conditions groups in a rule | The request must match **every** group (logical AND). |

#### Manage rules {#manage}

Each rule shows whether it is enabled or disabled. To disable or delete a single rule, select the ellipsis (**...**) menu on the rule, then select **[!UICONTROL Disable]** or **[!UICONTROL Delete]**. To update every rule at once, select **[!UICONTROL Enable all rules]**, **[!UICONTROL Disable all rules]**, or **[!UICONTROL Delete all rules]**.

To remove every condition from a conditions group, select the corresponding delete option, such as **[!UICONTROL Delete all referer conditions]**.

#### Supported headers {#headers}

Header conditions can evaluate the following request headers:

| HTTP header | Description |
| --- | --- |
| `user-agent` | A header which lets servers and network peers identify the application, operating system, vendor, and/or version of the requesting user agent. |
| `content-type` | Indicates the original media type of the resource (prior to any content encoding applied for sending). |
| `referer` | Identifies the address of the web page from which the resource has been requested. |
| `sec-ch-ua` | Provides the brand and significant version for each brand associated with the browser in a comma-separated list. |
| `sec-ch-ua-mobile` | Indicates whether the browser is on a mobile device. It can also be used by a desktop browser to indicate a preference for a mobile user experience. |
| `sec-ch-ua-platform` | Provides the platform or operating system on which the user agent is running. For example: "Windows" or "Android". |
| `sec-ch-ua-platform-version` | Provides the version of the operating system on which the user agent is running. |
| `sec-ch-ua-arch` | Provides the user-agent's underlying CPU architecture, such as ARM or x86. |
| `sec-ch-ua-model` | Indicates the device model on which the browser is running. |
| `sec-ch-ua-bitness` | Provides the "bitness" of the user-agent's underlying CPU architecture. This is the size in bits of an integer or memory address—typically 64 or 32 bits. |
| `sec-ch-ua-wow64` | Indicates whether a user agent binary is running in 32-bit mode on 64-bit Windows. |

### Evaluation order {#evaluation-order}

Bot detection evaluates each request against the enabled detection methods in the following order. Evaluation stops at the first match, and that match determines the [bot score](#bot-score).

1. **Bot detection rules**: Rules are evaluated in the order that they're listed. If the request matches a rule, that rule's classification applies, whether **[!UICONTROL Bot]** or **[!UICONTROL Not Bot]**, and no later rules are evaluated.
2. **IAB/ABC list**: If the request matches the list, it is classified as bot traffic.
3. **Signal-based detection**: Evaluates only requests that didn't match a rule or the IAB/ABC list.

If a request doesn't match any enabled method, it receives a score of `0`.

Because rules run first, a rule that classifies traffic as **[!UICONTROL Not Bot]** overrides both the IAB/ABC list and signal-based detection. For example, if a request matches the IAB/ABC list and also matches a **[!UICONTROL Not Bot]** rule, the request receives a score of `0`.

## Rule examples {#examples}

The following examples show how to combine conditions groups and classifications. The IP addresses are placeholders; replace them with your own values.

| Goal | Conditions groups | Classify matching traffic as |
| --- | --- | --- |
| Flag traffic from a single IP address | IP address is `192.0.2.10` | [!UICONTROL Bot] |
| Flag traffic from either of two IP addresses | IP address is `192.0.2.10` or `192.0.2.20` | [!UICONTROL Bot] |
| Flag traffic from a range of IP addresses | IP range is `192.0.2.0` to `192.0.2.255` | [!UICONTROL Bot] |
| Flag traffic from an IP address only when it has a specific referrer | Group 1: IP address is `192.0.2.10`<br/>Group 2: `referer` starts with `www.example.com` | [!UICONTROL Bot] |
| Flag desktop browser traffic from either of two IP addresses when it has a specific referrer | Group 1: IP address is `192.0.2.10` or `192.0.2.20`<br/>Group 2: `referer` starts with `www.example.com`<br/>Group 3: `sec-ch-ua-mobile` contains `?0` | [!UICONTROL Bot] |
| Prevent traffic from a trusted network, such as a partner gateway, from being classified as bot traffic | IP range is `198.51.100.0` to `198.51.100.255` | [!UICONTROL Not Bot] |

## Bot score {#bot-score}

Every detection method writes its result to the `botDetection.score` field of the event's XDM data:

```json
{
  "botDetection": {
    "score": 1
  }
}
```

The score is a number from `0` through `1`. A score of `0` means that the event isn't considered bot traffic. The score that an event receives depends on which detection method identifies it:

| Detection result | Score |
| --- | --- |
| Matches the IAB/ABC list | `1` |
| Matches a rule that classifies traffic as **[!UICONTROL Bot]** | `1` |
| Matches a rule that classifies traffic as **[!UICONTROL Not Bot]** | `0` |
| Evaluated by signal-based detection | A decimal value from `0` through `1`. Higher values indicate greater confidence that the event comes from a bot. |

If you use the score in downstream logic, such as [dynamic datastream configuration](/help/datastreams/dynamic-configurations/overview.md) rules, account for decimal values instead of checking only for a score of `1`.
