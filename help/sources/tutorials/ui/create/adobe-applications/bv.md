---
title: Connect Adobe Brand Visibility To Experience Platform
description: Learn how to bring your Adobe Brand Visibility data into Experience Platform
---
# Connect Adobe Brand Visibility to Experience Platform

To learn how to use the Adobe Brand Visibility source connector to ingest insights AI-generated data into Adobe Experience Platform, read this guide. 

## Get started

This tutorial requires a working understanding of the following components of Experience Platform:

* [Experience Data Model (XDM) System](../../../../../xdm/home.md): The standardized framework by which Experience Platform organizes customer experience data.

* [Sandboxes](../../../../../sandboxes/home.md): Experience Platform provides virtual sandboxes which partition a single Experience Platform instance into separate virtual environments to help develop and evolve digital experience applications.

See [Adobe Brand Visibility source connector](/help/sources/connectors/adobe-applications/bv.md) for an overview of the source connector, the [prerequisites](/help/sources/connectors/adobe-applications/bv.md#prerequisites), and a [reference](/help/sources/connectors/adobe-applications/bv.md#about-the-dataset) to the data that is ingested to Experience Platform as part of the source connector.

## Set up

1. In Experience Platform, select the sandbox in which you want the dataset. A site can be allocated only once, so make sure this sandbox is the one you want.  
1. Go to **[!UICONTROL Sources]**, then **[!UICONTROL Catalog]**, then Adobe applications. On the **[!UICONTROL Adobe Brand Visibility]** card, select **[!UICONTROL Set up]** the first time. After that, the card shows **[!UICONTROL Add data]**.

   ![Select Brand Visibility from Sources](/help/sources/images/tutorials/create/bv/aep-sources-select-bv.png)

1. Select **[!UICONTROL Add data]**. 

   ![Add data to Brand Visibility source](/help/sources/images/tutorials/create/bv//aep-sources-bv-add-data.png)

1. On the ➊ **[!UICONTROL Select data]** step:
   
   1. Select the site from the **[!UICONTROL Site name]** table. Once a site is allocated to a dataflow, you cannot select the site again in that or any other sandbox. 

      ![Step 1 of the Brand Visibility source configuration](/help/sources/images/tutorials/create/bv/bv-source-step-1.png)

   1. Select **[!UICONTROL Next]**.

1. On the ➋ **[!UICONTROL Dataflow detail]** step:
   
   1. Enter a **[!UICONTROL Dataflow name]** and an optional **[!UICONTROL Description]**. You can also subscribe to the alerts **[!UICONTROL Sources Dataflow Run Start]**, **[!UICONTROL Sources Dataflow Run Success]**, and **[!UICONTROL Sources Dataflow Run Failure]**.

      ![Step 2 of the Brand Visibulity source configuration](/help/sources/images/tutorials/create/bv/bv-source-step-2.png)

   1. Select **[!UICONTROL Next]**. 
  
1. On the ➌ **[!UICONTROL Review]** step:
   
   1. Check the connection and the dataset assignment.
   
      ![Step 3 of the Brand Visibility source configuration](/help/sources/images/tutorials/create/bv/bv-source-step-3.png)

   1. Select **[!UICONTROL Finish]**.

The dataset is assigned automatically and no field mapping is required.

>[!IMPORTANT]
>
>A site can be allocated only once. To use the site in a different sandbox, delete the dataflow that the site is allocated to. Deleting the dataflow impacts any Customer Journey Analytics connection or data view that relies on the data from this source.
>


## Verification

Use the following procedure to verify the connection:

1. Confirm ABV site and CDN-log readiness.

   For each ABV site:

   * Confirm the exact site or domain covered by CDN log forwarding.
   * Confirm that the site is available to select in the Brand Visibility source within Experience Platform. A site is available based on the availability of parsed CDN logs in Brand Visibility.
   * Do not proceed on a general statement that "CDN logs are enabled." Proceed when the specific ABV site is available to select.
   * Confirm that Brand Visibility is receiving or detecting logs for that site.

1. Verify the dataset in Experience Platform.

   After you create the dataflow:
   1. Log in to **[!UICONTROL Experience Platform]**.
   1. Select the sandbox in which you created the dataflow.
   1. Locate the dataset for your Brand Visibility site in **[!UICONTROL Datasets]**.
   1. Confirm that the dataset is associated with the expected Brand Visibility site.
   1. Record the **[!UICONTROL Dataset ID]** and linked **[!UICONTROL Schema]**.
   1. Review the dataset record count, latest ingestion information, and available sample data where permitted.
   1. Open the linked schema and verify the expected XDM structure:
      * Class: **[!UICONTROL XDM Summary Metrics]**
      * Field group: **[!UICONTROL CDN Requests Summary]**
      * Object: **[!UICONTROL cdn]**
      * Expected dimensions and metrics, such as **[!UICONTROL botType]**, **[!UICONTROL cdnProvider]**, **[!UICONTROL url]**, **[!UICONTROL host]**, **[!UICONTROL status]**, **[!UICONTROL requests]**, and **[!UICONTROL timeToFirstByte]**.


## Troubleshoot

Review the following steps if issues occur:

* The dataset does not appear in Experience Platform.

  Verify that:

  * The IMS organization is correct.
  * The selected Experience Platform sandbox is correct.
  * The source was enabled after CDN log forwarding was working.
  * The dataset name or ID supplied by Adobe was used.
  * The dataset was created for the correct Brand Visibility site.

* The dataset exists but contains no expected data.

  Verify that: 
  * CDN logs are being forwarded for the exact Brand Visibility site.
  * Brand Visibility is receiving or detecting logs for the site.
  * The site or domain in the CDN configuration matches the Brand Visibility site.
  * The managed connector was enabled after CDN log readiness was confirmed.
  * The selected date range includes the period after log ingestion began.

* The site is not in the list. 

  Verify that:
 
  * A site is available to select based on the availability of parsed CDN logs in Brand Visibility. 
  * CDN log forwarding is set up and working for the site. 
 
* The site cannot be selected. 
  
  Be aware that once a site is allocated to a dataflow, it cannot be selected again in that or any other sandbox. To use the site in a different sandbox, delete the dataflow that the site is allocated to. The site can then be selected again. Deleting the dataflow impacts any Customer Journey Analytics connection or data view that relies on the data from this source. 

* The dataflow shows a failed status. 
 
  Use the **[!UICONTROL Monitoring]** dashboard. The **[!UICONTROL Sources]** overview notes that a source dataflow that fails continuously for 30 days is disabled automatically.


## Completion criteria


The  connector is ready to use for further integration when all of the following are confirmed:

* CDN logs are forwarded to and received by Brand Visibility for each requested ABV site.
* Each Brand Visibility site is available to select in the Adobe Brand Visibility source.
* You enabled the Adobe Brand Visibility source in the intended sandbox.
* The per-site summary dataset appears in that sandbox.
* You verified the dataset and its XDM schema.


## Integrations

For the integration of Brand Visibility with Adobe applications, see:

* [Brand Visibility to Customer Journey Analytics integration](https://experienceleague.adobe.com/en/docs/analytics-platform/using/integrations/bv/bv)
  