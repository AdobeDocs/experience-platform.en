---
title: Total Data Volume Metric
description: Learn about the new Total Data Volume metric and how it replaces the previous average profile richness metric.
exl-id: 4b21d25c-b82b-4d1a-83ce-b510f02fd160
TQID: 'https://experienceleague.adobe.com/rw9ErvR7VeAB1UeNF0tA-nDcY5kG2MbC5Oo5RA9Yvbw'
product_v2:
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Total Data Volume metric

Total Data Volume replaces the previous Average Profile Richness metric as a simpler and more explainable way to track usage against your Profile Store entitlement.

**Total Data Volume = Addressable Audience × Average Profile Richness**  

This metric reflects the total amount of data stored in the **Profile Store** and available for use in Real-Time Customer Profile engagement workflows. It does **not** include any data stored in the **data lake**. This change provides a more focused and transparent view of data relevant to profile-based personalization and engagement.

## Frequently asked questions {#faq}

The following section lists frequently asked questions about this update.

### Why has this change been done?

This change has been done to simplify the process of staying in compliance with license entitlement metrics. We've often heard from customers that they find Average Profile Richness difficult to understand and manage against. With this change, we hope that you will be able to better understand and manage your licensed usage of the Real-Time Customer Profile.

### Does this change in metric change my Profile store entitlement?

No. Your Profile store entitlement will remain the same as before, since the Total Data Volume is equivalent to the Addressable Audience multiplied by your entitled Average Profile Richness.

### Does this change affect the entitlement packages I purchased?

No. You will still get the benefits of the entitlement packages that you previously purchased.

### How come I see a different value for my Total Data Volume compared to my Profile store entitlement?

Total Data Volume represents the **total** amount of data available for Profile to use in engagement workflows. The measurement has been updated to be more deterministic and explainable. Most users should **not** see a significant change between their Total Data Volume and their total profile storage. If you have any concerns, please raise a ticket with your customer service representative.

### How is Total Data Volume calculated? Does it include Data Lake storage?

Total Data Volume is calculated using the following formula:

**Total Data Volume = Addressable Audience × Average Profile Richness**

This metric reflects the total amount of data stored in the Profile Store that is available for Real-Time Customer Profile to use in engagement workflows. It does **not** include any data stored in the data lake.

Previously, some legacy offers used a "total storage" metric that combined both Profile Store and Data Lake usage. However, Total Data Volume is limited to Profile Store only, providing a more focused view of data relevant to profile-based engagement.

### Why does volume decrease less? {#volume-profile-count}

Total Data Volume counts Profile Store storage across all Profile-enabled datasets, including system-generated datasets. It equals Addressable Audience multiplied by Average Profile Richness. After data expiration or profile deletions, the remaining profiles can hold more data on average. Total Data Volume can therefore decrease less than your profile count, or remain unchanged.

To identify storage contributors, [review dataset-level storage usage](/help/landing/license-usage-and-guardrails/data-management-best-practices.md) and include system-generated datasets before sorting by **[!UICONTROL Profile Storage]**.

### Do I need to recreate my changes to continue managing my Average Profile Richness?

No. Any actions, such as filtering, disabling profile for datasets, as well as setting up Experience event expirations and Pseudonymous Profile data expirations will continue to play a role in managing the Total Data Volume.

### Why is the file I ingested into the sandbox a different size compared to the Total Data Volume?

Profile optimizes data for quick processing to execute the personalization and engagement workflows that the system is designed for. The file size on the client-side may be different from the Total Data Volume because of factors including the type of encoding, compression, and format.

### Does this change apply to SKUs that have a shared limit for both Profile and data lake?

Customers that are on SKUs that have shared Average Profile Richness between Profile and data lake will continue to see the Total Consumed Storage metric, and will **not** see the Average Profile Richness metric.
