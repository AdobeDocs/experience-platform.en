---
title: Profile export behavior by destination type
description: Learn how profile export behavior differs across destination types, including aggregation, triggering events, and the fields that are included in each export.
exl-id: 2be62843-0644-41fa-a860-ccd65472562e
TQID: 'https://experienceleague.adobe.com/DCZplb-dOVBCw3VGErsd1uCvdKfpLubZ-oDuidXFCn4'
product_v2:
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
feature_v2:
  - id: f6ac78a3-5b59-40f5-a37d-45df5303d3a3
    internal-label: Dashboards
subfeature_v2:
  - id: ed0d8d0e-04b9-4326-be72-a0fbca265377
    internal-label: Integrations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
---
# Profile export behavior by destination type

There are several destination types in [!DNL Experience Platform], as shown in the diagram below. These destinations have slightly different export patterns with regards to what triggers a destination export and what is included in an export, as described in the sections further below.

>[!IMPORTANT]
>
>This documentation page only describes the profile export behavior for the connections highlighted at the bottom of the diagram.

![Types of destinations diagram](/help/destinations/assets/how-destinations-work/types-of-destinations-v4.png){width="750" zoomable="yes"}

## Message aggregation in streaming destinations {#message-aggregation}

Before diving into specific information per destination type, it is important to understand the concept of message aggregation for *streaming destinations*.

[!DNL Experience Platform] destinations export data to API-based integrations as HTTPS calls. Once the destinations service is notified by other upstream services that profiles have been updated as a result of batch ingestion, streaming ingestion, batch segmentation, streaming segmentation or identity graph changes, data is exported and sent to streaming destinations.

Profiles are aggregated into HTTPS messages before being dispatched to destination API endpoints. 

Take the [Facebook destination](/help/destinations/catalog/social/facebook.md) with a *[configurable aggregation](/help/destinations/destination-sdk/functionality/destination-configuration/aggregation-policy.md)* policy as an example - data is sent in an aggregated fashion, where the destinations service takes all the incoming data from the profile service upstream and aggregates it by one of the following, before dispatching it to Facebook: 

* Number of records (maximum of 10,000) or
* Time window interval (300 seconds) 
  
Whichever of the thresholds above is first met triggers an export to Facebook. So, in the [!DNL Facebook Custom Audiences] dashboard, you might see audiences coming in from [!DNL Experience Platform] in 10,000 record increments. You might be seeing 10,000 records every 2-3 minutes because the data gets processed and aggregated faster than the 300 seconds export interval, and gets sent faster, so about every 2-3 minutes until all records have been processed. If there are insufficient records to make up a 10,000 batch, then the current number of records will be sent as is when the time window threshold is met, so you might see smaller batches sent to Facebook as well.

As another example, consider the [HTTP API destination](/help/destinations/catalog/streaming/http-destination.md), which has a *[best effort aggregation](/help/destinations/destination-sdk/functionality/destination-configuration/aggregation-policy.md)* policy, with `maxUsersPerRequest: 10`. This means that a maximum of ten profiles will be aggregated before an HTTP call is fired to this destination, but [!DNL Experience Platform] tries to dispatch profiles to the destination as soon as the destinations service receives updated re-evaluation information from an upstream service. 

The aggregation policy is configurable, and destination developers can decide how to configure the aggregation policy to best meet the rate limitations of the API endpoints downstream. Read more about [aggregation policy](/help/destinations/destination-sdk/functionality/destination-configuration/aggregation-policy.md) in the Destination SDK documentation. 

## Enterprise streaming export {#enterprise-streaming-export}

>[!IMPORTANT]
>
> Enterprise destinations are available only to [Adobe Real-Time Customer Data Platform Ultimate](https://helpx.adobe.com/legal/product-descriptions/real-time-customer-data-platform.html) customers.

The [enterprise destinations](/help/destinations/destination-types.md#advanced-enterprise-destinations) in [!DNL Experience Platform] are Amazon Kinesis, Azure Event Hubs, and HTTP API.

[!DNL Experience Platform] optimizes the profile export behavior to your enterprise destination, to only export data to your API endpoint when relevant updates to a profile have occurred following audience qualification or other significant events. Profiles are exported to your destination in the following situations:

* The profile update was determined by a change in [audience membership](/help/xdm/field-groups/profile/segmentation.md) for at least one of the audiences mapped to the destination. For example, the profile has qualified for one of the audiences mapped to the destination or has exited one of the audiences mapped to the destination.
* The profile update was determined by a change in the [identity map](/help/xdm/field-groups/profile/identitymap.md). For example, a profile who had already qualified for one of the audiences mapped to the destination has been added a new identity in the identity map attribute.
* The profile update was determined by a change in attributes for at least one of the attributes mapped to the destination. For example, one of the attributes mapped to the destination in the mapping step is added to a profile.

In all the cases described above, only the profiles where relevant updates have occurred are exported to your destination. For example, if an audience mapped to the destination flow has a hundred members, and five new profiles qualify for the segment, the export to your destination is incremental and only includes the five new profiles.

>[!NOTE]
>
>All the mapped attributes are exported for a profile, no matter where the changes lie. So, in the example above all the mapped attributes for those five new profiles will be exported even if the attributes themselves haven't changed.

### What each enterprise export includes {#enterprise-behavior}

Regarding the data that is exported for a given profile, it is important to understand the two different concepts of *what determines a data export to your enterprise destination* and *which data is included in the export*.

|What determines a destination export | What is included in the destination export |
|---------|----------|
|<ul><li>Mapped attributes and segments serve as the cue for a destination export. This means that if the `segmentMembership` status of a profile changes to `realized` or `exiting` or any mapped attributes are updated, a destination export would be kicked off.</li><li>Since identities cannot currently be mapped to enterprise destinations, changes in any identity on a given profile also determine destination exports.</li><li>A change for an attribute is defined as any update on the attribute, whether or not it is the same value. This means that an overwrite on an attribute is considered a change even if the value itself has not changed.</li></ul> | <ul><li>The `segmentMembership` object includes the segment mapped in the activation dataflow, for which the status of the profile has changed following a qualification or segment exit event. Note that other unmapped segments for which the profile qualified for can be part of the destination export, if these segments belong to the same [merge policy](/help/profile/merge-policies/overview.md) as the segment mapped in the activation dataflow. </li><li>All identities in the `identityMap` object are included as well ([!DNL Experience Platform] currently does not support identity mapping in the enterprise destination).</li><li>Only the mapped attributes are included in the destination export.</li></ul> |

{style="table-layout:fixed"}

>[!IMPORTANT]
>
>Enterprise destinations stream backfill data when activating profiles to a destination. This means that the first data export after configuring an activation workflow to a destination will include profiles who qualified for the activated audience prior to the audience being mapped to the destination. 

Audience reactivation to the same destination does not repeat this backfill, as explained in the [audience reactivation FAQ](/help/destinations/destinations-faq.md#low-match-rates-reactivation).

>[!BEGINSHADEBOX]

For example, consider this dataflow to an HTTP destination where three audiences are selected in the dataflow, and four attributes are mapped to the destination.  

![enterprise destination dataflow](/help/destinations/assets/catalog/http/profile-export-example-dataflow.png){width="750" zoomable="yes"}

A profile export to the destination can be determined by a profile qualifying for or exiting one of the *three mapped segments*. However, in the data export, in the `segmentMembership` object, other unmapped audiences might appear, if that particular profile is a member of them and if these share the same merge policy as the audience that triggered the export. If a profile qualifies for the **Customer with DeLorean Cars** audience but is also a member of the **Watched "Back to the Future" movie** and **Science fiction fans** segments, then these other two audiences will also be present in the `segmentMembership` object of the data export, even though these are not mapped in the dataflow, if these share the same merge policy with the **Customer with DeLorean Cars** segment.

From a profile attributes point of view, any changes to the four attributes mapped above will determine a destination export and any of the four mapped attributes present on the profile will be present in the data export.

>[!ENDSHADEBOX]

>[!TIP]
>
> You can see examples of exported data to various enterprise destinations in the [Amazon Kinesis](/help/destinations/catalog/cloud-storage/amazon-kinesis.md#exported-data), [Azure Event Hubs](/help/destinations/catalog/cloud-storage/azure-event-hubs.md#exported-data), and [HTTP API](/help/destinations/catalog/streaming/http-destination.md#exported-data) destination documentation pages.

## Streaming API-based destinations {#streaming-api-based-destinations}

The profile export behavior for streaming destinations such as Facebook, Trade Desk, and other API-based integrations is similar to the behavior described above for enterprise destinations.

Examples of streaming destinations are the destinations belonging to the [social and advertising categories](/help/destinations/destination-types.md#categories) in the catalog.

[!DNL Experience Platform] optimizes the profile export behavior to your streaming destination, to only export data to streaming API-based destinations when relevant updates to a profile have occurred following audience qualification or other significant events. Profiles are exported to your destination in the following situations:

* The profile update was determined by a change in [audience membership](/help/xdm/field-groups/profile/segmentation.md) for at least one of the audiences mapped to the destination. For example, the profile has qualified for one of the audiences mapped to the destination or has exited one of the audiences mapped to the destination.
* The profile update was determined by a change in the [identity map](/help/xdm/field-groups/profile/identitymap.md) for an identity namespace that is marked for export for this destination instance. For example, a profile who had already qualified for one of the audiences mapped to the destination has been added a new identity in the identity map attribute.
* The profile update was determined by a change in attributes for at least one of the attributes mapped to the destination. For example, one of the attributes mapped to the destination in the mapping step is added to a profile.
* Consent changes for a profile when automated consent enforcement is configured and a profile opts out. Automated consent enforcement will send an audience exited event to the destination so that the profile is not included in any targeting at the destination.

In all the cases described above, only the profiles where relevant updates have occurred are exported to your destination. For example, if an audience mapped to the destination flow has a hundred members, and five new profiles qualify for the segment, the export to your destination is incremental and only includes the five new profiles.

>[!NOTE]
>
>All the mapped attributes are exported for a profile, no matter where the changes lie. So, in the example above, all the mapped attributes for those five new profiles are exported even if the attributes themselves have not changed.

[!DNL Experience Platform] monitors attributes for changes at the sandbox and [merge policy](/help/profile/merge-policies/overview.md) level, not per destination. If audiences that use the same merge policy are mapped to two different destinations in the same sandbox, and one of those destinations maps an [object field](/help/xdm/ui/fields/object.md) (a field that contains its own sub-fields, also called child fields), that object field is added to the shared set of monitored attributes for the merge policy.

As a result, a change to a child field of that object field can trigger an export to the other destination, even when that destination's own mapping does not include the object field or child field. An overwrite of a field with the same value also counts as a change, and can trigger an export.

If you have several streaming destinations in the same sandbox, and the mapped audiences share a merge policy, you might see more exports than expected. To reduce unnecessary exports, review which destinations have audiences mapped to them that share a merge policy, and limit object field mappings to only the child fields each destination needs.

For example, consider two streaming destinations, Destination A and Destination B, in the same sandbox. Audiences that use the same merge policy are mapped to each destination.

* Destination A maps the object field `person.loyalty`, which contains the child field `loyaltyId`.
* Destination B maps a different field, `person.demographics.age`, and does not map `person.loyalty` or `loyaltyId`.

These two fields are otherwise unrelated. The only connection is that the audiences mapped to each destination use the same merge policy, which causes the shared set of monitored attributes to include both fields. Because Destination A's mapping adds `person.loyalty` to that shared set, a change to `loyaltyId` can also trigger an export to Destination B, even though Destination B never mapped that object field.

If `loyaltyId` is overwritten with the same value, this still counts as a change. Both Destination A and Destination B can receive an export as a result.

Every change event counts toward the **[!UICONTROL Profiles received]** metric for a dataflow run. **[!UICONTROL Identities activated]** shows the identities that result from processing those change events. Both metrics are often higher than the number of profiles in your audiences. To review these metrics, read [Monitor dataflows for destinations](/help/dataflows/ui/monitor-destinations.md#dataflow-runs-for-streaming-destinations). To control which types of profile changes trigger exports, use [When to activate](/help/destinations/ui/when-to-activate.md).

### What each streaming export includes {#streaming-behavior}

Regarding the data that is exported for a given profile, it is important to understand the two different concepts of what determines a data export to your streaming API destination and which data is included in the export.

|What determines a destination export | What is included in the destination export |
|---------|----------|
|<ul><li>Mapped attributes and segments serve as the cue for a destination export. This means that if the `segmentMembership` status of a profile changes to `realized` or `exiting` or any mapped attributes are updated, a destination export starts.</li><li>A change in the identity map is defined as an identity that is added to or removed from the [identity graph](/help/identity-service/features/identity-graph-viewer.md) of the profile, for identity namespaces that are mapped for export.</li><li>A change for an attribute is defined as any update on the attribute, whether or not it is the same value. This means that an overwrite on an attribute is considered a change even if the value itself has not changed.</li><li>Attributes are monitored for changes at the sandbox and merge policy level, not per destination. If the audiences mapped to another destination use the same merge policy as the audiences mapped to yours, a change to an attribute mapped by that other destination can trigger an export to yours, even if your destination does not map that attribute.</li></ul> | <ul><li>The segments that are mapped to the destination and have changed will be included in the `segmentMembership` object. In some scenarios they might be exported using multiple calls. Also, in some scenarios, some segments that have not changed might be included in the call as well. In any case, only mapped segments will be exported.</li><li>All identities from the namespaces that are mapped to the destination in the `identityMap` object are also included.</li><li>Only the mapped attributes are included in the destination export.</li></ul> |

{style="table-layout:fixed"}

>[!IMPORTANT]
>
>Streaming API destinations stream backfill data when activating profiles to a destination. This means that the first data export after configuring an activation workflow to a destination will include profiles who qualified for the activated audience prior to the audience being mapped to the destination. 

>[!BEGINSHADEBOX]

For example, consider this dataflow to a streaming destination where three audiences are selected in the dataflow.

![Two steps of the activation workflow. In the Select segments step, the Basic Site Active, City - Dallas, and Customers with DeLorean cars audiences are selected. In the Mapping step, three source fields are mapped to email identity target fields.](/help/destinations/assets/how-destinations-work/streaming-destination-example-dataflow.png){width="750" zoomable="yes"}

A profile export to the destination can be determined by a profile qualifying for or exiting one of the three mapped segments. If a profile qualified for the **Customer with DeLorean Cars** segment, this qualification triggers an export. The other audiences (**City - Dallas** and **Basic Site Active**) might be exported as well in case the profile has that audience present with one of the possible statuses (`realized` or `exited`). Unmapped audiences (like **Science fiction fans**) are not exported.

From a profile attributes point of view, any changes to the three attributes mapped above determine a destination export.

>[!ENDSHADEBOX]

## Batch (file-based) destinations {#file-based-destinations}

When exporting profiles to [file-based destinations](/help/destinations/destination-types.md#file-based) in [!DNL Experience Platform], there are three types of schedules (listed below) and two file export options (full or incremental files) that you can use. All these settings are set on an audience level, even when multiple audiences are mapped to a single destination dataflow.

* Scheduled exports: Configure a destination, add one or more segments, select if you want to export full or incremental files and select a set time each day or several times per day when files should be exported. For example, a 5 PM export time means that whichever profiles are qualified for the audience will be exported at 5 PM. 
* After segment evaluation: The export is triggered immediately after the daily audience evaluation job runs. This means that the exported profile numbers in the file are as close as possible to the latest evaluated population of the segment.
* On demand exports ([export file now](/help/destinations/ui/export-file-now.md)): Based on the latest audience evaluation job, a full file is exported one-time on top of regularly scheduled exports.

In any of the export situations above, the exported files include the profiles that qualified for the export, alongside the columns you selected as XDM attributes for export.

>[!TIP]
>
>When a streaming audience is mapped to a batch destination, there is a higher likelihood that the number of profiles in the exported file is closer to the number of users in the segment. This is because there is a higher chance that the latest audience evaluation has run closer to the export time.

### Incremental file exports {#incremental-file-exports}

Not all updates on a profile qualify a profile to be included in incremental file exports. For example, if an attribute was added to or removed from a profile, that does not include the profile in the export. 

However, when the `segmentMembership` attribute on a profile changes, the profile will be included in exported files. In other words, if the profile becomes part of the audience or is removed from the audience, it is included in incremental file exports.

Similarly, if a new identity (new email address, phone number, ECID, and so on) is added to a profile in the [identity graph](/help/identity-service/features/identity-graph-viewer.md), that will trigger the profile to be included in a new incremental file export. 

If a new audience is added to a destination mapping, that does not affect qualifications and exports for another segment. Export schedules are configured individually per audience and files are exported separately for every segment, even if the audiences have been added to the same destination dataflow.

>[!BEGINSHADEBOX]

For example, in the export setting illustrated below, where an audience is exporting incremental file updates, note the following circumstances where a profile is included in an incremental file export or not: 

![Export setting with several selected attributes.](/help/destinations/assets/how-destinations-work/export-selection-batch-destination.png){width="750" zoomable="yes"}

* A profile *is* included in an incremental file export when it qualifies or disqualifies for the segment.
* A profile *is* included in an incremental file export when a new phone number is added to the identity graph.
* A profile *is not* included in an incremental file export when the value of any of the mapped XDM fields like `xdm: loyalty.points`, `xdm: loyalty.tier`, `xdm: personalEmail.address` is updated on a profile.
* Whenever the `segmentMembership.status` XDM field is mapped in the destination activation workflow, profiles exiting the audience *are also included* in exported incremental files, with an `exited` status.

>[!ENDSHADEBOX]

### What each file export includes {#file-based-export-details}

Based on the information in the section above, the profile export behavior to file-based destinations can be summarized as described below:

The export schema is inferred from the data in each batch. If a selected attribute has no non-null values in the batch, the exported file omits that column, including its header. Files from different export runs can therefore contain different columns. There is no setting to include empty columns.

If your downstream system requires a fixed schema, add any missing columns during post-processing.

**Full file exports**

The full active population of the audience is exported every day.

|What determines a destination export | What is included in the exported file |
|---------|----------|
|<ul><li>The export schedule set in the UI or API and user action (selecting [Export file now](/help/destinations/ui/export-file-now.md) in the UI or using the [ad-hoc activation API](/help/destinations/api/ad-hoc-activation-api.md)) determine the start of a destination export.</li></ul> | In full file exports, the entire active profile population of a segment definition, based on the latest audience evaluation, is included with each file export. The file includes the latest values for each selected XDM attribute that has at least one non-null value in the batch. Profiles in exited status are not included in the file export. |

{style="table-layout:fixed"}

**Incremental file exports**

In the first file export after setting up the activation workflow, the entire population of the audience is exported. In subsequent exports, only the modified profiles are exported. 

|What determines a destination export | What is included in the exported file |
|---------|----------|
|<ul><li>The export schedule set in the UI or API determines the start of a destination export.</li><li>Any changes in audience membership of a profile, whether it qualifies or disqualifies from the segment, or changes in identity maps, qualify a profile to be included in incremental exports. Changes in attributes for a profile *do not* qualify a profile to be included in incremental exports.</li></ul> | <p>The profiles for which the audience membership has changed, along with the latest values for each selected XDM attribute that has at least one non-null value in the batch.</p><p>Profiles with the exited status are included in destination exports, if the `segmentMembership.status` XDM field is selected in the mapping step.</p> |

{style="table-layout:fixed"}

>[!TIP]
>
>As a reminder, changes in identity maps for a profile qualify it to be included in an incremental file export. Changes in attribute values *do not* qualify it to be included in an incremental file export.

## Next steps {#next-steps}

After reading this document, you now know what to expect to see in profile exports to streaming, enterprise, and file-based destinations. 

Next, you can read about how [identities are handled](/help/destinations/how-destinations-work/identity-handling.md) in the activation workflow. To control which profile changes trigger exports to streaming destinations, read [When to activate](/help/destinations/ui/when-to-activate.md). To review export metrics for your dataflow runs, read [Monitor dataflows for destinations](/help/dataflows/ui/monitor-destinations.md).
