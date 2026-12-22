---
keywords: Experience Platform;insights;customer ai;popular topics;customer ai segments
solution: Experience Platform, Real-Time Customer Data Platform
feature: Customer AI
title: Create Audiences with Predicted Scores
description: When a prediction run completes, predicted propensity scores are automatically consumed by Profiles. Enriching Profiles with Customer AI scores allows for the creation of audiences to find audiences based on their propensity scores. This section provides steps for creating audiences using Audience Builder.
exl-id: ac81f798-f599-4a8d-af25-c00c92e74b4e
TQID: 'https://experienceleague.adobe.com/PxH6ueD8AhgcHy8Jy6a-itezQ-p543PLPInSBp205Xo'
product_v2:
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
  - id: fdddec33-c9cb-4459-b8b6-2664395a6f10
    internal-label: Real-Time Customer Data Platform
feature_v2:
  - id: f5a6b7c8-5003-4003-9003-500000000003
    internal-label: Services
subfeature_v2:
  - id: af7d4edc-6e6b-4176-bf14-907faf40ebd4
    internal-label: Customer AI
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
---
# Create audiences with predicted scores

When a prediction run completes, predicted propensity scores are automatically consumed by Profiles. Enriching Profiles with Customer AI scores allows for the creation of audiences to find audiences based on their propensity scores. This section provides steps for creating audiences using Audience Builder. For a more robust tutorial on creating audiences, please see the [Audience Builder user guide](/help/segmentation/ui/audience-builder.md).

>[!IMPORTANT]
>
>In order to utilize this method, Real-Time Customer Profile needs to be enabled for the dataset.

In the Experience Platform UI, select **[!UICONTROL Audiences]** in the left navigation, followed by **[!UICONTROL Create audience]**. 

![The Create audience button is highlighted within Audience Portal.](../images/user-guide/select-create-audience.png)

**Audience Builder** appears. Within the **[!UICONTROL Attributes]** section, select **[!UICONTROL Add field]**, followed by the **[!UICONTROL XDM Individual Profile]** folder and the folder with the namespace of your organization to find the **[!UICONTROL CustomerAI]** folder. 

![The CustomerAI folder is highlighted within the Discovery Panel.](../images/user-guide/results.png)

The **[!UICONTROL CustomerAI]** folder contains the results of prediction runs and are named after the instance the scores belong to. Select an instance folder to access results, including the score of the instance. To add the score to your audience, select **[!UICONTROL Add field]**. 

![The Add field button is highlighted for the Score attribute.](../images/user-guide/add-score.png)

Within the **Audience properties** section, provide a name for the audience. Select **[!UICONTROL Save as draft]** to save the audience as a draft or **[!UICONTROL Publish]** to save and publish the audience.

![The Audience properties section is highlighted, as well as the options to save the audience.](../images/user-guide/properties.png)

## Next steps

By following this tutorial, you have successfully found audiences based on their propensity scores using Audience Builder. You can now target your audiences by activating them to destinations. See the [destinations overview](/help/destinations/home.md) for more information.
