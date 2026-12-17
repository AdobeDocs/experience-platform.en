---
title: Amazon S3 connection
description: Create a live outbound connection to your Amazon Web Services (AWS) S3 storage to periodically export CSV data files from Adobe Experience Platform into your own S3 buckets.
exl-id: 6a2a2756-4bbf-4f82-88e4-62d211cbbb38
TQID: 'https://experienceleague.adobe.com/-h6BFd9aG7cQhkkWhrfuUD249bNLrCyur4XGoMrVDSI'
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
---
# [!DNL Amazon S3] connection {#s3-connection}

Connect to your [!DNL Amazon S3] storage to export data files from [!DNL Adobe CX Enterprise] applications into your own buckets.

If you arrived to this page from [Real-Time CDP Collaboration](https://experienceleague.adobe.com/en/docs/real-time-cdp-collaboration/using/home), see [Activate audiences from Real-Time CDP Collaboration](#activate-collaboration) for the details specific to that application.

## Supported [!DNL Adobe CX Enterprise] applications {#supported-applications}

This destination is available in the following [!DNL Adobe CX Enterprise] applications:

* [[!DNL Real-Time CDP]](../../../rtcdp/home.md)
* [[!DNL Real-Time CDP Collaboration]](https://experienceleague.adobe.com/en/docs/real-time-cdp-collaboration/using/home)

## Destination changelog {#changelog}

+++ View changelog

 
|Release month|Update type|Description|
|---|---|---|
|August 2026| Functionality and documentation update | Adobe now includes your Organization ID as the `sts:ExternalId` on every `AssumeRole` call for assumed role authentication. Read more about it in the [authentication section](#assumed-role-authentication). |
|January 2024| Functionality and documentation update | The Amazon S3 destination connector now supports a new assumed role authentication type. Read more about it in the [authentication section](#assumed-role-authentication). |
|July 2023|Functionality and documentation update| With the July 2023 Experience Platform release, the [!DNL Amazon S3] destination provides new functionality, as listed below: <br><ul><li>[Dataset export support](/help/destinations/ui/export-datasets.md)</li><li>Additional [file naming options](/help/destinations/ui/activate-batch-profile-destinations.md#scheduling).</li><li>Ability to set custom file headers in your exported files via the [improved mapping step](/help/destinations/ui/activate-batch-profile-destinations.md#mapping).</li><li>[Ability to customize the formatting of exported CSV data files](/help/destinations/ui/batch-destinations-file-formatting-options.md).</li></ul> |

{style="table-layout:auto"}

+++

## Connect to your [!DNL Amazon S3] storage through API or UI {#connect-api-or-ui}

* To connect to your [!DNL Amazon S3] storage location using the Experience Platform user interface, read the sections [Connect to the destination](#connect) and [Activate audiences to this destination](#activate) below.
* To connect to your [!DNL Amazon S3] storage location programmatically, read the guide on how to [activate audiences to file-based destinations by using the Flow Service API tutorial](../../api/activate-segments-file-based-destinations.md).

## Supported audiences {#supported-audiences}

This section describes which types of audiences you can export to this destination. The supported audiences differ depending on the [!DNL Adobe CX Enterprise] application from which you activate them to this destination.

### [!DNL Real-Time CDP] {#supported-audiences-rtcdp}

The following audiences are supported when you activate from [!DNL Real-Time CDP]:

| Audience origin | Supported | Description |
|---------|----------|----------|
| [!DNL Segmentation Service] | Yes | Audiences generated through the Experience Platform [Segmentation Service](../../../segmentation/home.md).|
| All other audience origins | Yes | This category includes all audience origins outside of audiences generated through the [!DNL Segmentation Service]. Read about the [various audience origins](/help/segmentation/ui/audience-portal.md#customize). Some examples include: <ul><li> custom upload audiences [imported](../../../segmentation/ui/audience-portal.md#import-audience) into Experience Platform from CSV files,</li><li> look-alike audiences, </li><li> federated audiences, </li><li> audiences generated in other Experience Platform apps such as [!DNL Adobe Journey Optimizer], </li><li> and more. </li></ul> |

{style="table-layout:auto"}

Supported audiences by audience data type:

| Audience data type | Supported | Description | Use cases |
|--------------------|-----------|-------------|-----------|
| [People audiences](/help/segmentation/types/people-audiences.md) | Yes | Based on customer profiles, allowing you to target specific groups of people for marketing campaigns. | Frequent buyers, cart abandoners |
| [Account audiences](/help/segmentation/types/account-audiences.md) | Yes | Target individuals within specific organizations for account-based marketing strategies. | B2B marketing |
| [Prospect audiences](/help/segmentation/types/prospect-audiences.md) | Yes | Target individuals who are not yet customers but share characteristics with your target audience. | Prospecting with third-party data |
| [Dataset exports](/help/catalog/datasets/overview.md) | Yes | Collections of structured data stored in the [!DNL Adobe Experience Platform] Data Lake. | Reporting, data science workflows |

{style="table-layout:auto"}

### [!DNL Real-Time CDP Collaboration] {#supported-audiences-collaboration}

In [!DNL Real-Time CDP Collaboration], you can [source audiences](https://experienceleague.adobe.com/en/docs/real-time-cdp-collaboration/using/setup/source-audiences/onboard-audiences) from [!DNL Adobe Experience Platform] or other cloud sources. Audiences in [!DNL Real-Time CDP Collaboration] are made up of [match keys](https://experienceleague.adobe.com/en/docs/real-time-cdp-collaboration/using/connect/establishing-connections#match-keys). You can use these audiences within a Collaboration for data collaboration or paid media activities.

## Export type and frequency {#export-type-frequency}

See the table below for information about the destination export type and frequency.

| Item | Type | Notes |
|---------|----------|---------|
| Export type | **[!UICONTROL Profile-based]** | You are exporting all members of a segment, together with the desired schema fields (for example: email address, phone number, last name), as chosen in the mapping step of the [destination activation workflow](../../ui/activate-batch-profile-destinations.md#mapping).|
| Export frequency | **[!UICONTROL Batch]** | Batch destinations export files to downstream platforms in increments of three, six, eight, twelve, or twenty-four hours. Read more about [batch file-based destinations](/help/destinations/destination-types.md#file-based).|

{style="table-layout:auto"}

![Amazon S3 profile-based export type highlighted in the UU.](../../assets/catalog/cloud-storage/amazon-s3/catalog.png){width="750" zoomable="yes"}

## Export datasets {#export-datasets}

This destination supports dataset exports. For complete information on how to set up dataset exports, read the tutorials: 

* How to [export datasets using the Experience Platform user interface](/help/destinations/ui/export-datasets.md). 
* How to [export datasets programmatically using the Flow Service API](/help/destinations/api/export-datasets.md).

## File format of the exported data {#file-format}

When exporting *audience data*, Experience Platform creates a `.csv`, `parquet`, or `.json` file in the storage location that you provided. For more information about the files, see the [supported file formats for export](../../ui/activate-batch-profile-destinations.md#supported-file-formats-export) section in the audience activation tutorial.

When exporting *datasets*, Experience Platform creates a `.parquet` or `.json` file in the storage location that you provided. For more information about the files, see the [verify successful dataset export](../../ui/export-datasets.md#verify) section in the export datasets tutorial.

## File encryption {#file-encryption}

### Encryption standard

When you provide an **[!UICONTROL Encryption key]**, Experience Platform encrypts each exported file with standard OpenPGP, as defined by [RFC 4880](https://www.rfc-editor.org/rfc/rfc4880). The encrypted file is a binary OpenPGP message with a `.gpg` extension. You can decrypt the file with any standard OpenPGP client, including GnuPG with the `gpg --decrypt` command.

The implementation uses standard OpenPGP without a proprietary variant.

### Key handling

Amazon S3 uses hybrid encryption:

* A random AES-128 session key encrypts the file content.
* The session key is encrypted with your RSA public key. RSA does not encrypt the file content directly.
* A new session key is generated for each file. Each encrypted file starts with a random 16-byte prefix that randomizes the cipher state, so no key material is reused across an export.

### Encryption process

The encryption process uses AES-128 in OpenPGP CFB mode. The payload is ZLIB-compressed before encryption. GCM and CBC modes are not supported. No RSA key size restriction is enforced. You can use 2048-bit, 3072-bit, or 4096-bit RSA keys. Provide the public key as a Base64-encoded key or a raw ASCII-armored PGP public key block.

### Key custody

Adobe stores only your public key. Adobe does not request, transmit, or store your private key. Experience Platform encrypts outbound files but does not decrypt them.

### Integrity protection

Files are encrypted but not digitally signed. Integrity is protected by the OpenPGP Modification Detection Code (MDC), which uses SHA-1 for this packet type. The MDC detects tampering and is not a digital signature. This protection does not rely on SHA-1 collision resistance.

### Transport encryption

File encryption applies to all destinations. Encryption is applied as a stream while each file is written to the destination, so no unencrypted object is ever placed in your Amazon S3 bucket. File encryption is separate from transport encryption. Amazon S3 delivery uses HTTPS and TLS.

## Connect to the destination {#connect}

>[!IMPORTANT]
>
>To connect to the destination, you need the **[!UICONTROL View Destinations]** and **[!UICONTROL Manage Destinations]** [access control permissions](/help/access-control/home.md#permissions). Read the [access control overview](/help/access-control/ui/overview.md) or contact your product administrator to obtain the required permissions.

To connect to this destination, follow the steps described in the [destination configuration tutorial](../../ui/connect-destination.md). In the destination configuration workflow, fill in the fields listed in the two sections below.

### Authenticate to destination {#authenticate}

>[!CONTEXTUALHELP]
>id="platform_destinations_connect_s3_rsa"
>title="RSA public key"
>abstract="Optionally, you can attach your RSA-formatted public key to add encryption to your exported files. View an example of a correctly formatted key in the documentation link below."

To authenticate to the destination, fill in the required fields and select **[!UICONTROL Connect to destination]**. The Amazon S3 destination supports two authentication methods: 

* Access key and secret key authentication
* Assumed role authentication

#### Authentication with S3 access key and secret key {#s3-access-key-secret-key-auth}

Use this authentication method when you want to input your Amazon S3 access key and secret key to allow Experience Platform to export data to your Amazon S3 properties.

![Image of the required fields when selecting access key and secret key authentication.](/help/destinations/assets/catalog/cloud-storage/amazon-s3/access-key-secret-key-authentication.png){width="500" zoomable="yes"}

* **[!DNL Amazon S3] access key** and **[!DNL Amazon S3] secret key**: In [!DNL Amazon S3], generate an `access key - secret access key` pair to grant Experience Platform access to your [!DNL Amazon S3] account. Learn more in the [Amazon Web Services documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html).
* **[!UICONTROL Encryption key]**: Optionally, you can attach your RSA-formatted public key to add encryption to your exported files. View an example of a correctly formatted encryption key in the image below.

    ![Image showing an example of a correctly formatted PGP key in the UI.](../../assets/catalog/cloud-storage/sftp/pgp-key.png){zoomable="yes"}

#### Authentication with S3 assumed role {#assumed-role-authentication}

>[!CONTEXTUALHELP]
>id="platform_destinations_connect_s3_assumed_role"
>title="Assumed role authentication"
>abstract="Use this authentication type if you prefer not to share account keys and secret keys with Adobe. Instead, Experience Platform connects to your Amazon S3 location using role-based access. Paste the ARN of the role that you created in AWS for the Adobe user. The pattern is similar to `arn:aws:iam::800873819705:role/destinations-role-customer` "

Use this authentication type if you prefer not to share account keys and secret keys with Adobe. Instead, Experience Platform connects to your Amazon S3 location using role-based access. 

![Image of the required fields when selecting assumed role authentication.](/help/destinations/assets/catalog/cloud-storage/amazon-s3/assumed-role-authentication.png){width="500" zoomable="yes"}

* **[!DNL Role]**: Paste the ARN of the role that you created in AWS for the Adobe user. The pattern is similar to `arn:aws:iam::800873819705:role/destinations-role-customer`. See the steps below for detailed guidance on how to configure S3 access correctly.
* **[!UICONTROL Encryption key]**: Optionally, you can attach your RSA-formatted public key to add encryption to your exported files. View an example of a correctly formatted encryption key in the image below.

To do this, you need to create in the AWS console an assumed role for Adobe with the [right required permissions](#minimum-permissions-iam-user) to write to your Amazon S3 buckets.

**Create a policy with the required permissions**

1. Open the AWS Console and go to IAM > Policies > Create policy
2. Select Policy Editor > JSON and add the permissions below.

    ```json

    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "VisualEditor0",
                "Effect": "Allow",
                "Action": [
                    "s3:PutObject",
                    "s3:GetObject",
                    "s3:DeleteObject",
                    "s3:GetBucketLocation",
                    "s3:ListMultipartUploadParts"
                ],
                "Resource": "arn:aws:s3:::bucket/folder/*"
            },
            {
                "Sid": "VisualEditor1",
                "Effect": "Allow",
                "Action": [
                    "s3:ListBucket"
                ],
                "Resource": "arn:aws:s3:::bucket"
            }
        ]
    }
    ```

3. On the next page, enter a name for your policy and save it for reference. You'll need this policy name when creating the role in the next step.

**Create user role in your S3 customer account**

1. Open the AWS Console and go to IAM > Roles > Create new role
2. Select **Trusted entity type** > **AWS account**
3. Select **An AWS account** > **Another AWS account** and enter the Adobe account ID: `670664943635`
4. Add permissions using the policy created earlier
5. Enter a role name (for example, `destinations-role-customer`). The role name should be treated as confidential, similar to a password. It can be up to 64 characters long and can contain alphanumeric characters and the following special characters: `+=,.@-_`. Then verify that:
    * The Adobe account ID `670664943635` is present in the **[!UICONTROL Select trusted entities]** section
    * The policy created earlier is present in **[!UICONTROL Permissions policy summary]**

**Provide the role for Adobe to assume**

After creating the role in AWS, you need to provide the role ARN to Adobe. The ARN follows this pattern: `arn:aws:iam::800873819705:role/destinations-role-customer`

You can find the ARN on the main page after creating the role in the AWS console. You will use this ARN when creating the destination.

**Verify role permissions and trust relationships**

Ensure that your role has the following configuration:

* **Permissions**: The role should have permissions to access S3 (either full access or the minimal permissions provided in the **Create a policy with the required permissions** step above)
* **Trust relationships**: The role should have the root Adobe account (`670664943635`) in its trust relationships

**Secure your role with an external ID (Recommended)**

Add an `sts:ExternalId` condition to your IAM role's trust policy to ensure that only calls made on behalf of your organization can assume the role.

Adobe automatically includes your Adobe IMS Organization ID as the `sts:ExternalId` value on every `AssumeRole` call. No setup is required on the Adobe side.

In AWS, set the `sts:ExternalId` condition in your trust policy to your Adobe IMS Organization ID:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::670664943635:root"
            },
            "Action": "sts:AssumeRole",
            "Condition": {
                "StringEquals": {
                    "sts:ExternalId": "your-organization-id"
                }
            }
        }
    ]
}
```

Replace `your-organization-id` with your Adobe IMS Organization ID. Once you add the condition, AWS checks it on every `AssumeRole` call:

* If the incoming `sts:ExternalId` matches the value in your trust policy, AWS allows the role to be assumed.
* If it does not match, or if the call has no `sts:ExternalId` at all, AWS denies the request.

Adding this condition is optional and does not break existing assumed role connections, since Adobe already sends the correct value on every call. Adobe recommends adding it to all assumed role connections. For more information, see the [AWS documentation on using an external ID](https://aws.amazon.com/blogs/security/how-to-use-external-id-when-granting-access-to-your-aws-resources/).

**Alternative: Restrict to specific Adobe user (Optional)**

If you prefer not to allow the entire Adobe account, you can restrict access to only the specific Adobe user. To do this, edit the trust policy with the following configuration:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::670664943635:user/destinations-adobe-user"
            },
            "Action": "sts:AssumeRole",
            "Condition": {}
        }
    ]
}
```

For more information, see the [AWS documentation on creating roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-user.html).

### Fill in destination details {#destination-details}

>[!CONTEXTUALHELP]
>id="platform_destinations_connect_s3_bucket"
>title="Bucket name"
>abstract="Must be between 3 and 63 characters long. Must begin and end with a letter or number. Must contain only lowercase letters, numbers, or hyphens ( - ). Must not be formatted as an IP address (for example, 192.100.1.1)."

>[!CONTEXTUALHELP]
>id="platform_destinations_connect_s3_folderpath"
>title="Folder path"
>abstract="Must contain only characters A-Z, a-z, 0-9 and can include the following special characters: `/!-_.'()"^[]+$%.*"`. To create a folder per audience file, insert the macro `/%SEGMENT_NAME%` or `/%SEGMENT_ID%` or `/%SEGMENT_NAME%/%SEGMENT_ID%` into the text field. Macros can only be inserted at the end of the folder path. View macro examples in the documentation."
>additional-url="https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/cloud-storage/overview.html#use-macros" text="Use macros to create a folder in your storage location"

To configure details for the destination, fill in the required and optional fields below. An asterisk next to a field in the UI indicates that the field is required.

* **[!UICONTROL Name]**: Enter a name that will help you identify this destination.
* **[!UICONTROL Description]**: Enter a description of this destination.
* **[!UICONTROL Bucket name]**: Enter the name of the [!DNL Amazon S3] bucket to be used by this destination.
* **[!UICONTROL Folder path]**: Enter the path to the destination folder that will host the exported files. Folder paths support only the `%SEGMENT_ID%` and `%SEGMENT_NAME%` macros. Date and time macros (`%DATETIME%` and `%TIMESTAMP%`) are supported in file names only, not in folder paths. To organize exports into dated folders, move the files after delivery.
* **[!UICONTROL File type]**: Select the format Experience Platform should use for the exported files. When selecting the [!UICONTROL CSV] option, you can also [configure the file formatting options](../../ui/batch-destinations-file-formatting-options.md).
* **[!UICONTROL Compression format]**: Select the compression type that Experience Platform should use for the exported files.
* **[!UICONTROL Include manifest file]**: Toggle this option on if you'd like the exports to include a manifest JSON file that contains information about the export location, export size, and more. The manifest is named using the format `manifest-<<destinationId>>-<<dataflowRunId>>.json`. View a [sample manifest file](/help/destinations/assets/common/manifest-d0420d72-756c-4159-9e7f-7d3e2f8b501e-0ac8f3c0-29bd-40aa-82c1-f1b7e0657b19.json). The manifest file includes the following fields:
  * `flowRunId`: The [dataflow run](/help/dataflows/ui/monitor-destinations.md#dataflow-runs-for-batch-destinations) which generated the exported file. 
  * `scheduledTime`: The time in UTC when the file was exported. 
  * `exportResults.sinkPath`: The path in your storage location where the exported file is deposited. 
  * `exportResults.name`: The name of the exported file.
  * `size`: The size of the exported file, in bytes.

>[!TIP]
>
>Use `%SEGMENT_ID%` and `%SEGMENT_NAME%` to create a custom folder in your [!DNL Amazon S3] storage for each exported audience file. For examples, read [Use macros to create a folder in your storage location](/help/destinations/catalog/cloud-storage/overview.md#use-macros). To add dates and times to exported file names, read [Configure file names](/help/destinations/ui/activate-batch-profile-destinations.md#configure-file-names).

### Enable alerts {#enable-alerts}

You can enable alerts to receive notifications on the status of the dataflow to your destination. Select an alert from the list to subscribe to receive notifications on the status of your dataflow. For more information on alerts, see the guide on [subscribing to destinations alerts using the UI](../../ui/alerts.md).

When you are finished providing details for your destination connection, select **[!UICONTROL Next]**.

### Required [!DNL Amazon S3] permissions {#required-s3-permission}

To successfully connect and export data to your [!DNL Amazon S3] storage location, create an Identity and Access Management (IAM) user for [!DNL Experience Platform] in [!DNL Amazon S3] and assign permissions for the following actions:

* `s3:DeleteObject`
* `s3:GetBucketLocation`
* `s3:GetObject`
* `s3:ListBucket`
* `s3:PutObject`
* `s3:ListMultipartUploadParts`

#### Minimum required permissions for IAM assumed role authentication {#minimum-permissions-iam-user}

When configuring the IAM role as a customer, make sure that the permission policy associated with the role includes the required actions to the target folder in the bucket and the `s3:ListBucket` action for the root of the bucket. View below an example of the minimum permissions policy for this authentication type:

```json

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:GetObject",
                "s3:DeleteObject",
                "s3:GetBucketLocation",
                "s3:ListMultipartUploadParts"
            ],
            "Resource": "arn:aws:s3:::bucket/folder/*"
        },
        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": "arn:aws:s3:::bucket"
        }
    ]
}  

```

## Activate audiences to this destination {#activate}

You can activate audiences to this destination from [!DNL Real-Time CDP] or from a [!DNL Real-Time CDP Collaboration] project.

### Activate audiences from [!DNL Real-Time CDP] {#activate-rtcdp}

>[!IMPORTANT]
>
>* To activate data, you need the **[!UICONTROL View Destinations]**, **[!UICONTROL Activate Destinations]**, **[!UICONTROL View Profiles]**, and **[!UICONTROL View Segments]** [access control permissions](/help/access-control/home.md#permissions). Read the [access control overview](/help/access-control/ui/overview.md) or contact your product administrator to obtain the required permissions.
>* To export *identities*, you need the **[!UICONTROL View Identity Graph]** [access control permission](/help/access-control/home.md#permissions). <br> ![Select identity namespace highlighted in the workflow to activate audiences to destinations.](/help/destinations/assets/overview/export-identities-to-destination.png "Select identity namespace highlighted in the workflow to activate audiences to destinations."){width="100" zoomable="yes"}

See [Activate audience data to batch profile export destinations](../../ui/activate-batch-profile-destinations.md) for instructions on activating audiences to this destination.

### Activate audiences from [!DNL Real-Time CDP Collaboration] {#activate-collaboration}

For instructions on activating audiences to this destination from a [!DNL Real-Time CDP Collaboration] project, see the [Configure and manage cloud storage destinations in [!DNL Real-Time CDP Collaboration]](https://experienceleague.adobe.com/en/docs/real-time-cdp-collaboration/using/destinations/manage-destinations).

## Validate successful data export {#exported-data}

To verify if data has been exported successfully, check your [!DNL Amazon S3] storage and make sure that the exported files contain the expected profile populations.

## IP address allowlist {#ip-address-allow-list}

Refer to the [IP address allowlist](ip-address-allow-list.md) article if you need to add Adobe IPs to an allowlist.