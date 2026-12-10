---
title: Bot Detection Information Schema Field Group
description: Learn about the Bot Detection Information schema field group.
exl-id: 8ade14a8-9a34-4060-95b2-812d1a21deeb
TQID: 'https://experienceleague.adobe.com/Vz2-I-KoJ-hFWNKbazTS752eSJWhq4uIQLbzMlL-Glk'
product_v2:
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
---
# [!UICONTROL Bot Detection Information] schema field group

[!UICONTROL Bot Detection Information] is a standard schema field group for the [[!DNL XDM ExperienceEvent] class](../../classes/experienceevent.md). The field group provides information about bot-generated traffic. When you [configure bot detection for a datastream](/help/datastreams/bot-detection.md), the [!DNL Edge Network] uses this field group to record its bot detection results on each event.

![A diagram of the [!UICONTROL Bot Detection Information] field group.](../../images/field-groups/bot-detection-information.png)

| Display name | Property | Data type | Description |
| --- | --- | --- | --- |
| [!UICONTROL Bot Detection] | `botDetection` | object | Provides information about bot-generated traffic. |
| [!UICONTROL Score] | `score` | number | The bot probability score from zero through one. A score of zero means that the traffic is not a bot, and higher values indicate greater confidence that the traffic is from a bot. The score can be any decimal value in this range, not only zero or one. See [Bot score](/help/datastreams/bot-detection.md#bot-score) for details. |
| [!UICONTROL Name] | `name` | string | The name of the detected bot, such as `Google Bot`. |

For more details on the field group, refer to the public XDM repository:

* [Populated example](https://github.com/adobe/xdm/blob/master/components/fieldgroups/experience-event/experienceevent-bot-detection.example.1.json)
* [Full schema](https://github.com/adobe/xdm/blob/master/components/fieldgroups/experience-event/experienceevent-bot-detection.schema.json)
