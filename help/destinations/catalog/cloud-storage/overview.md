---
keywords: cloud storage destination;cloud storage
title: Cloud Storage destinations overview
description: Adobe Experience Platform can deliver your audiences as data files to your Amazon S3, AWS Kinesis, Azure Event Hubs, or SFTP cloud storage locations.
exl-id: d29f0a6e-b323-4f78-bbd0-dee2f1e0fedb
TQID: 'https://experienceleague.adobe.com/csV0sZp7zEsiQvkTcb34Or0L3Aj51E57TmghOfK6ONo'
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Cloud storage destinations overview {#cloud-storage-destinations}

## Overview {#overview}

[!DNL Adobe Experience Platform] can deliver your audiences as data files to your cloud storage locations. This enables you to send audiences and their profile attributes to your internal systems, via CSV files for [!DNL Amazon S3], [!DNL Azure Blob], [!DNL Azure Data Lake Storage Gen2], [!DNL Data Landing Zone], [!DNL Google Cloud Storage], and SFTP. For [!DNL Amazon Kinesis] and [!DNL Azure Event Hubs] destinations, data is streamed out of Experience Platform in [!DNL JSON] format.

![Adobe cloud storage destinations](../../assets/catalog/cloud-storage/cloud-storage-destinations.png){width="750" zoomable="yes"}

## Supported cloud storage destinations {#supported-destinations}

[!DNL Adobe Experience Platform] supports data exports to the following cloud storage destinations:

* [Amazon Kinesis connection](amazon-kinesis.md)
* [Amazon S3 connection](amazon-s3.md)
* [Azure Blob connection](azure-blob.md)
* [Azure Data Lake Storage Gen2](adls-gen2.md)
* [Azure Event Hubs connection](azure-event-hubs.md)
* [Data Landing Zone](data-landing-zone.md)
* [Google Cloud Storage](google-cloud-storage.md)
* [SFTP connection](sftp.md)

## Connect to a new cloud storage destination {#connect-destination}

To send audiences to cloud storage destinations for your campaigns, Experience Platform must first connect to the destination. See the [destination creation tutorial](../../ui/connect-destination.md) for detailed information on setting up a new destination.


## Use macros to create a folder in your storage location {#use-macros}

>[!NOTE]
>
> [!DNL Amazon S3] folder paths support only the `%SEGMENT_ID%` and `%SEGMENT_NAME%` macros. For [!DNL Amazon S3], date and time macros are supported in file names only. For details, read [Amazon S3 destination details](/help/destinations/catalog/cloud-storage/amazon-s3.md#destination-details).

To create a custom folder per audience file in your storage location, you can use macros in the folder path input field. Insert the macros at the end of the input field, as shown below.

![How to use macros to create a folder in your storage](../../assets/catalog/cloud-storage/workflow/macros-folder-path.png){width="750" zoomable="yes"}  

The examples below reference a sample audience `Luxury Audience` with ID `25768be6-ebd5-45cc-8913-12fb3f348615`.

**Macro 1: `%SEGMENT_NAME%`**

Input: `acme/campaigns/2021/%SEGMENT_NAME%`
Folder path in your storage location: `acme/campaigns/2021/Luxury Audience`

**Macro 2: `%SEGMENT_ID%`**

Input: `acme/campaigns/2021/%SEGMENT_ID%`
Folder path in your storage location: `acme/campaigns/2021/25768be6-ebd5-45cc-8913-12fb3f348615`

**Macro 3: `%SEGMENT_NAME%/%SEGMENT_ID%`**

Input: `acme/campaigns/2021/%SEGMENT_NAME%/%SEGMENT_ID%`
Folder path in your storage location: `acme/campaigns/2021/Luxury Audience/25768be6-ebd5-45cc-8913-12fb3f348615`

**Further macros**

For cloud storage destinations other than [!DNL Amazon S3], use the following additional macros to create a custom folder structure:

* `%DATETIME%` or `%TIMESTAMP%`: Add a folder name based on the file export time. Use `MMDDYYYY_HHMMSS` for `%DATETIME%` or a 10-digit Unix timestamp for `%TIMESTAMP%`. Neither macro is supported in [!DNL Amazon S3] folder paths.
* `%DESTINATION_NAME%`: Add a folder based on the destination dataflow name. This macro is not supported in [!DNL Amazon S3] folder paths.

## Data export type {#export-type}

Cloud storage destinations support the following export types: 

* **Profile-based export**. This means that you are exporting details about the individuals in the audience. These details are needed for personalization and can include attributes, events, audience memberships, and more.
* **Dataset export**. Use this functionality to export entire datasets to cloud storage destinations. [Read more](/help/destinations/ui/export-datasets.md) about the functionality.
* **[!DNL Real-Time CDP Collaboration] audience export**. Export [!DNL Real-Time CDP Collaboration] audiences that contain match keys to cloud storage destinations. These audiences are activated from a [!DNL Real-Time CDP Collaboration] project rather than from the standard Experience Platform audience activation workflow.

## Next steps {#next-steps}

After selecting which one of the [supported cloud destinations](#supported-destinations) you would like to use, read the [connect to destinations tutorial](/help/destinations/ui/connect-destination.md) to learn how to establish a connection to the destination. Then, read the activation tutorial to file-based destinations to learn how to start [exporting](/help/destinations/ui/activate-batch-profile-destinations.md) data to your cloud storage destination.
