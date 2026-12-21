---
title: SFTP connection
description: Create a live outbound connection to your SFTP server to periodically export delimited data files from Adobe Experience Platform.
exl-id: 27abfc38-ec19-4321-b743-169370d585a0
TQID: 'https://experienceleague.adobe.com/jKSSje0ZycU-dtNXnDtr-qEIVXFj6j8U3oW01xGRTW4'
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
# SFTP connection

Connect to your SFTP server to export data files from [!DNL Adobe CX Enterprise] applications.

If you arrived to this page from [Real-Time CDP Collaboration](https://experienceleague.adobe.com/en/docs/real-time-cdp-collaboration/using/home), see [Activate audiences from Real-Time CDP Collaboration](#activate-collaboration) for the details specific to that application.

## Supported [!DNL Adobe CX Enterprise] applications {#supported-applications}

This destination is available in the following [!DNL Adobe CX Enterprise] applications:

* [[!DNL Real-Time CDP]](../../../rtcdp/home.md)
* [[!DNL Real-Time CDP Collaboration]](https://experienceleague.adobe.com/en/docs/real-time-cdp-collaboration/using/home)

## Destination changelog {#changelog}

With the July 2023 [!DNL Experience Platform] release, the SFTP destination provides new functionality, as listed below:

* [Dataset export support](/help/destinations/ui/export-datasets.md).
* Additional [file naming options](/help/destinations/ui/activate-batch-profile-destinations.md#scheduling).
* Ability to set custom file headers in your exported files via the [improved mapping step](/help/destinations/ui/activate-batch-profile-destinations.md#mapping).
* [Ability to customize the formatting of exported CSV data files](/help/destinations/ui/batch-destinations-file-formatting-options.md).

## Overview {#overview}

Create a live outbound connection to your SFTP server to periodically export delimited data files from [!DNL Adobe Experience Platform].

>[!IMPORTANT]
>
> While Experience Platform supports data exports to SFTP servers, the recommended cloud storage locations to export data are [!DNL Amazon S3] and [!DNL Azure Blob].

## Connect to SFTP through API or UI {#connect-api-or-ui}

* To connect to your SFTP storage location using the [!DNL Experience Platform] user interface, read the sections [Connect to the destination](#connect) and [Activate audiences to this destination](#activate) below.
* To connect to your SFTP storage location programmatically, read the [Activate audiences to file-based destinations by using the Flow Service API tutorial](../../api/activate-segments-file-based-destinations.md).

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

![SFTP profile-based export type highlighted in the destinations catalog.](../../assets/catalog/cloud-storage/sftp/catalog.png){width="750" zoomable="yes"}

## Export datasets {#export-datasets}

This destination supports dataset exports. For complete information on how to set up dataset exports, read the tutorials: 

* How to [export datasets using the Experience Platform user interface](/help/destinations/ui/export-datasets.md).
* How to [export datasets programmatically using the Flow Service API](/help/destinations/api/export-datasets.md).

## File format of the exported data {#file-format}

When exporting *audience data*, [!DNL Experience Platform] creates a `.csv`, `parquet`, or `.json` file in the storage location that you provided. For more information about the files, see the [supported file formats for export](../../ui/activate-batch-profile-destinations.md#supported-file-formats-export) section in the audience activation tutorial.

When exporting *datasets*, [!DNL Experience Platform] creates a `.parquet` or `.json` file in the storage location that you provided. For more information about the files, see the [verify successful dataset export](../../ui/export-datasets.md#verify) section in the export datasets tutorial.

## File encryption {#file-encryption}

### Encryption standard

When you provide an **[!UICONTROL Encryption key]**, Experience Platform encrypts each exported file with standard OpenPGP, as defined by [RFC 4880](https://www.rfc-editor.org/rfc/rfc4880). The encrypted file is a binary OpenPGP message with a `.gpg` extension. You can decrypt the file with any standard OpenPGP client, including GnuPG with the `gpg --decrypt` command.

The implementation uses standard OpenPGP without a proprietary variant.

### Key handling

SFTP uses hybrid encryption:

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

File encryption applies to all destinations. Encryption is applied as a stream while each file is written to the destination, so no unencrypted file is ever placed in your SFTP location. File encryption is separate from transport encryption. SFTP delivery uses SSH.

## SFTP server connection requirements {#sftp-connection-requirements}

To ensure successful data exports, you must configure your target SFTP server to allow a sufficient number of concurrent connections. If your SFTP server limits the number of simultaneous connections, you may experience export job failures, especially when exporting multiple audiences or datasets at the same time.

**Recommendation**
For optimal performance, your SFTP server should allow at least one concurrent connection for each audience or dataset being exported. At a minimum, the server should support at least 30% of the total number of audiences or datasets scheduled for export at the same time.

**Example**  
If you schedule exports for 100 audiences or datasets simultaneously, your SFTP server should allow at least 30 concurrent connections.

Properly configuring your SFTP server's connection limits helps prevent failed exports and ensures reliable data delivery from [!DNL Adobe Experience Platform].

## Supported SSH algorithms {#supported-ssh-algorithms}

If your SFTP server restricts which SSH algorithms it accepts, ensure it supports at least one algorithm from each category in the table below. The connection negotiates the standard intersection of the client and server algorithm lists. No additional algorithm restrictions are imposed. Each list is in order of preference.

| Algorithm type | Supported algorithms |
|---|---|
| Key exchange (KEX) | `curve25519-sha256`, `curve25519-sha256@libssh.org`, `ecdh-sha2-nistp256`, `ecdh-sha2-nistp384`, `ecdh-sha2-nistp521`, `diffie-hellman-group-exchange-sha256`, `diffie-hellman-group16-sha512`, `diffie-hellman-group18-sha512`, `diffie-hellman-group14-sha256` |
| Host key (server host key) | `ssh-ed25519`, `ecdsa-sha2-nistp256`, `ecdsa-sha2-nistp384`, `ecdsa-sha2-nistp521`, `rsa-sha2-512`, `rsa-sha2-256` |
| Cipher | `aes128-ctr`, `aes192-ctr`, `aes256-ctr`, `aes128-gcm@openssh.com`, `aes256-gcm@openssh.com` <br>The same ciphers apply in both directions, client to server and server to client. |
| Message authentication code (MAC) | `hmac-sha2-256-etm@openssh.com`, `hmac-sha2-512-etm@openssh.com`, `hmac-sha1-etm@openssh.com`, `hmac-sha2-256`, `hmac-sha2-512`, `hmac-sha1` <br>AES-GCM ciphers do not use a separate MAC. |
| Client public key authentication | `ssh-ed25519`, `ecdsa-sha2-nistp256`, `ecdsa-sha2-nistp384`, `ecdsa-sha2-nistp521`, `rsa-sha2-512`, `rsa-sha2-256` |

{style="table-layout:auto"}

The SFTP destination uses an SSH library embedded in the application. It does not use the OpenSSH client, so `~/.ssh/config` and equivalent files do not apply. Adobe acts as the SSH client. You or your SFTP provider manage the server configuration.

For a restricted SFTP server, run a test export before using the connection in production. Verify a test export with your own OpenPGP tooling before relying on the connection in production.

## Connect to the destination {#connect}

>[!IMPORTANT]
>
>To connect to the destination, you need the **[!UICONTROL View Destinations]** and **[!UICONTROL Manage Destinations]** [access control permissions](/help/access-control/home.md#permissions). Read the [access control overview](/help/access-control/ui/overview.md) or contact your product administrator to obtain the required permissions.

To connect to this destination, follow the steps described in the [destination configuration tutorial](../../ui/connect-destination.md). In the configure destination workflow, fill in the fields listed in the two sections below.

### Authentication information {#authentication-information}

>[!CONTEXTUALHELP]
>id="platform_destinations_connect_sftp_rsa"
>title="RSA public key"
>abstract="Optionally, you can attach your RSA-formatted public key to add encryption to your exported files. View an example of a correctly formatted key in the documentation link below."

>[!CONTEXTUALHELP]
>id="platform_destinations_connect_sftp_ssh"
>title="Private SSH key"
>abstract="The private SSH key must be an RSA-formatted, Base64-encoded string, and must not be password-protected. Enter the Base64 string on one continuous line, without spaces, other whitespace, or trailing end-of-line characters."

If you select the **[!UICONTROL SFTP with password]** authentication type to connect to your SFTP location:

![SFTP destination basic authentication with password.](../../assets/catalog/cloud-storage/sftp/stfp-basic-authentication.png){width="500" zoomable="yes"}

* **[!UICONTROL Domain]**: The address of your SFTP storage location.
* **[!UICONTROL Username]**: The username to log into your SFTP storage location.
* **[!UICONTROL Port]**: The port used by your SFTP storage location.
* **[!UICONTROL Password]**: The password to log into your SFTP storage location.
* **[!UICONTROL Encryption key]**: Optionally, you can attach your RSA-formatted public key to add encryption to your exported files. View an example of a correctly formatted encryption key in the image below.

  ![Image showing an example of a correctly formatted PGP key in the UI.](../../assets/catalog/cloud-storage/sftp/pgp-key.png){zoomable="yes"}


If you select the **[!UICONTROL SFTP with SSH key]** authentication type to connect to your SFTP location:

![SFTP destination SSH key authentication.](../../assets/catalog/cloud-storage/sftp/sftp-ssh-key-authentication.png){width="500" zoomable="yes"}

* **[!UICONTROL Domain]**: Fill in the IP address or the domain name of your SFTP account.
* **[!UICONTROL Port]**: The port used by your SFTP storage location.
* **[!UICONTROL Username]**: The username to log into your SFTP storage location.
* **[!UICONTROL SSH Key]**: The private SSH key used to sign in to your SFTP storage location. The private key must be an RSA-formatted, Base64-encoded string, and must not be password-protected. Enter the Base64 string on one continuous line, without spaces, other whitespace, or trailing end-of-line characters. Text editors can add line breaks or trailing end-of-line characters when you save the string.
* **[!UICONTROL Encryption key]**: Optionally, you can attach your RSA-formatted public key to add encryption to your exported files. View an example of a correctly formatted encryption key in the image below.

    ![Image showing an example of a correctly formatted PGP key in the UI.](../../assets/catalog/cloud-storage/sftp/pgp-key.png){zoomable="yes"}

>[!NOTE]
>
>If a valid SSH key returns `Error creating connection: Authentication failed`, check the Base64 string for whitespace or line breaks. These include carriage return and line feed (CR+LF) characters. Re-encode the key as one continuous Base64 line without whitespace, then try connecting again.
    
### Destination details {#destination-details}

After establishing the authentication connection to the SFTP location, provide the following information for the destination:

![Destination details fields for the SFTP destination.](../../assets/catalog/cloud-storage/sftp/sftp-destination-details.png){zoomable="yes"}

* **[!UICONTROL Name]**: Enter a name that helps you identify this destination in the [!DNL Experience Platform] user interface.
* **[!UICONTROL Description]**: Enter a description for this destination.
* **[!UICONTROL Folder path]**: Enter the path to the folder in your SFTP location where the files will be exported.
* **[!UICONTROL File type]**: Select the format [!DNL Experience Platform] should use for the exported files. When selecting the [!UICONTROL CSV] option, you can also [configure the file formatting options](../../ui/batch-destinations-file-formatting-options.md).
* **[!UICONTROL Compression format]**: Select the compression type that [!DNL Experience Platform] should use for the exported files.
* **[!UICONTROL Include manifest file]**: Toggle this option on if you'd like the exports to include a manifest JSON file that contains information about the export location, export size, and more. The manifest is named using the format `manifest-<<destinationId>>-<<dataflowRunId>>.json`. View a [sample manifest file](/help/destinations/assets/common/manifest-d0420d72-756c-4159-9e7f-7d3e2f8b501e-0ac8f3c0-29bd-40aa-82c1-f1b7e0657b19.json). The manifest file includes the following fields:
  * `flowRunId`: The [dataflow run](/help/dataflows/ui/monitor-destinations.md#dataflow-runs-for-batch-destinations) which generated the exported file. 
  * `scheduledTime`: The time in UTC when the file was exported. 
  * `exportResults.sinkPath`: The path in your storage location where the exported file is deposited. 
  * `exportResults.name`: The name of the exported file.
  * `size`: The size of the exported file, in bytes.

## Activate audiences to this destination {#activate}

You can activate audiences to this destination from [!DNL Real-Time CDP] or from a [!DNL Real-Time CDP Collaboration] project.

### Activate audiences from [!DNL Real-Time CDP] {#activate-rtcdp}

>[!IMPORTANT]
>
>* To activate data, you need the **[!UICONTROL View Destinations]**, **[!UICONTROL Activate Destinations]**, **[!UICONTROL View Profiles]**, and **[!UICONTROL View Segments]** [access control permissions](/help/access-control/home.md#permissions). Read the [access control overview](/help/access-control/ui/overview.md) or contact your product administrator to obtain the required permissions.
>* To export *identities*, you need the **[!UICONTROL View Identity Graph]** [access control permission](/help/access-control/home.md#permissions). <br> ![Select identity namespace highlighted in the workflow to activate audiences to destinations.](/help/destinations/assets/overview/export-identities-to-destination.png "Select identity namespace highlighted in the workflow to activate audiences to destinations."){width="100" zoomable="yes"}

See [Activate audience data to batch profile export destinations](../../ui/activate-batch-profile-destinations.md) for instructions on activating audiences to this destination.

### Activate audiences from [!DNL Real-Time CDP Collaboration] {#activate-collaboration}

For instructions on activating audiences to this destination from a [!DNL Real-Time CDP Collaboration] project, see the [Real-Time CDP Collaboration destinations overview](https://experienceleague.adobe.com/en/docs/real-time-cdp-collaboration/using/destinations/overview).

## Validate successful data export {#exported-data}

To verify if data has been exported successfully, check your SFTP storage and make sure that the exported files contain the expected profile populations.

## IP address allowlist {#ip-address-allow-list}

Refer to the [IP address allowlist](ip-address-allow-list.md) article if you need to add Adobe IPs to an allowlist.
