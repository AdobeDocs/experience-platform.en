---
title: Use first-party device IDs in Data Collection
description: Configure first-party device IDs (FPIDs) for durable identity in web implementations that send data to the Edge Network.
exl-id: 476eacee-0ba7-45f2-8888-e80b2107b17a
product_v2:
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
  - id: e1971122-7081-4556-9222-8a31bd71800c
    internal-label: Experience Cloud Services
feature_v2:
  - id: d5947817-d24b-4ba3-8126-2c3d66e9422b
    internal-label: Web SDK
  - id: a50ad69b-1331-40e9-b634-531a085a6a54
    internal-label: Identities
  - id: ca3d6bf4-a4af-4944-936b-8de1eb09f149
    internal-label: Datastreams
  - id: 6f307efa-2798-5b6d-8079-f765b66875c1
    internal-label: Cookies
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
autotag-review: '2026-11-05T22:08:57.077Z'
---
# Use first-party device IDs in Data Collection

The Experience Platform Edge Network uses ECIDs to identify website visitors. To improve identity durability on owned properties, you can set and manage your own device identifiers, known as first-party device IDs (FPIDs). The Edge Network uses the FPID to seed the ECID that Adobe solutions use.

This page assumes that you are familiar with ECIDs and `identityMap`. See [Identity in Data Collection](./overview.md) for more information.

## When to use FPIDs {#when-to-use}

Browser restrictions can shorten the life of cookies that Adobe uses to recognize returning visitors. If you need more durable identity on sites that your organization owns and controls, FPIDs let you manage your own device identifier and use it to seed the ECID.

FPIDs are supported for web implementations that use the Web SDK, including the Web SDK tag extension. They are ideal when your main goal is stronger identity persistence on domains your organization owns, or you want better continuity for reporting and personalization on owned web properties. They also allow you to set and manage a first-party cookie from infrastructure you control.

FPIDs are not the right tool when your main goal is app-to-web handoff or identity continuity across multiple domains. For those scenarios, see [mobile-to-web identity sharing](./mobile-to-web.md) and [cross-domain sharing](./cross-domain-sharing.md).

Benefits to using FPIDs include:

* Stronger persistence on owned properties.
* More control over how the device identifier is generated and managed.
* A durable foundation for analytics and personalization.

Tradeoffs to using FPIDs include:

* More implementation responsibility than relying on default identity behavior.
* Coordination across your server-side cookie logic and data collection configuration.
* Additional validation to confirm the identifier is being used as expected.

### High-level setup path

1. Generate and manage a first-party device ID on infrastructure you control.
1. Configure your implementation to read that ID either from a [first-party cookie](#setting-cookie-datastreams) or from the [identity payload](#identityMap).
1. Validate that returning visitors keep a consistent identity over time on your owned properties.

## How FPIDs work {#how-fpids-work}

The FPID passed to Adobe CX Enterprise is converted to an ECID using a deterministic algorithm. Each time the same FPID is sent to the Edge Network, the same ECID is seeded from the FPID. Once the FPID has been used to seed an ECID, it is dropped from the `identityMap` and replaced with the generated ECID. The FPID is not stored in Adobe Experience Platform or CX Enterprise solutions.

When both an ECID and FPID exist, the ECID is always used to identify the user first. This prioritization ensures that when an existing ECID is present in the browser cookie store, it remains the primary identifier and existing visitor counts do not risk inflation. For existing users, the FPID is not used to seed the ECID until the existing ECID expires or is deleted as a result of browser policy or manual action.

Identities are prioritized in the following order:

1. ECID included in the `identityMap`
1. ECID stored in a cookie
1. FPID included in the `identityMap`
1. FPID stored in a cookie

## Generate and set the FPID cookie {#set-fpid-cookie}

The Edge Network only accepts IDs that comply with the [UUIDv4 format](https://datatracker.ietf.org/doc/html/rfc4122). Device IDs not in UUIDv4 format are rejected.

* UUIDs are unique and random, with a negligible probability of collision.
* UUIDv4 cannot be seeded using IP addresses or any other personally identifiable information (PII).
* Libraries to generate UUIDs are available for every programming language.

### Server-side cookie setting {#set-cookie-server}

When setting a cookie through your own server, you can use various methods to help prevent the cookie from being restricted by browser policies:

* Generate cookies using server-side scripting languages
* Set cookies in response to an API request made to a subdomain or other endpoint on the site
* Generate cookies using a content management system (CMS)
* Generate cookies using a content delivery network (CDN)

First-party cookies are most effective when they are set using a server that uses a DNS [A record](https://datatracker.ietf.org/doc/html/rfc1035) (for IPv4) or [AAAA record](https://datatracker.ietf.org/doc/html/rfc3596) (for IPv6), as opposed to a DNS `CNAME` or JavaScript code.

>[!IMPORTANT]
>
>Cookies set using JavaScript's `document.cookie` method (including using the tag method [`cookie.set()`](../tags/cookie.md)) are almost never protected from browser policies that restrict cookie duration.

Note that `A` or `AAAA` records are only supported for setting and tracking cookies. The primary method for data collection is through a DNS `CNAME`. FPIDs are set using an `A` or `AAAA` record and sent to Adobe using a `CNAME`. The [Adobe-Managed Certificate Program](https://experienceleague.adobe.com/en/docs/core-services/interface/data-collection/adobe-managed-cert) allows you to configure a `CNAME` for data collection.

### When to set the cookie {#when-to-set-cookie}

The FPID cookie is ideally set before sending data to the Edge Network. If your implementation requires consent before collecting data, see [Consent with first-party device IDs](./consent.md#consent-with-fpids) for guidance on coordinating the FPID cookie with your consent flow. Visitor inflation is reduced when you ensure that the FPID is available to seed the ECID from the first request. In scenarios where that is not possible, an ECID is still generated using existing methods and acts as the primary identifier as long as the cookie exists. The FPID is not used to seed the ECID until the existing ECID is no longer present. Assuming the ECID is eventually impacted by a browser deletion policy, but the FPID is not, the FPID is used to seed the ECID on the next visit and on each subsequent visit.

### Setting the expiration {#set-expiration}

Adobe recommends carefully considering the lifetime of your FPID cookie. Make sure that you factor in your organization's privacy policy along with the laws and policies of the countries or regions in which your organization operates. Depending on your organization's setup, you could adopt a company-wide cookie-setting policy or one that varies for users in each locale where you operate. Regardless of initial cookie expiration, ensure that you include logic that extends the expiration each time a new site visit occurs.

### Cookie flags {#cookie-flags}

There are several cookie flags that impact how cookies are treated across different browsers:

* **`HTTPOnly`**: Cookies set using the `HTTPOnly` flag cannot be accessed using client-side scripts. This means that if you set an `HTTPOnly` flag when setting the FPID, you must use a server-side scripting language to read the cookie value for inclusion in the `identityMap`. If you choose to have the Edge Network read the value of the FPID cookie, setting the `HTTPOnly` flag ensures that the value is not accessible by client-side scripts but does not negatively affect the Edge Network's ability to read the cookie. The use of the `HTTPOnly` flag does not affect cookie policies that can restrict cookie lifetime. However, it is still something to consider as you set and read the value of the FPID.
* **`Secure`**: Cookies set with the `Secure` attribute are only sent to the server with an encrypted request over the HTTPS protocol. Using this flag can help ensure that man-in-the-middle attackers cannot easily access the cookie value. When possible, it is always a good idea to set the `Secure` flag.
* **`SameSite`**: The `SameSite` attribute lets servers determine whether cookies are sent with cross-site requests. The attribute provides some protection against cross-site forgery attacks. Three possible values exist: `Strict`, `Lax`, and `None`. Consult your internal team to determine which setting is right for your organization. If no `SameSite` attribute is specified, the default setting for some browsers is `SameSite=Lax`.

## Send the FPID to the Edge Network {#send-fpid}

You can send FPIDs to the Edge Network in two ways:

* **[Method 1](#setting-cookie-datastreams)**: Configure a `CNAME` for your Web SDK calls and include the name of your FPID cookie in your datastream configuration.
* **[Method 2](#identityMap)**: Include the FPID in the identity map.

### Method 1: Configure a `CNAME` and set a first-party ID cookie in your datastream {#setting-cookie-datastreams}

To set an FPID cookie from your own domain, you must configure your own `CNAME` for your Web SDK calls, then enable the First-party ID cookie functionality in your datastream configuration. A `CNAME` record in your DNS allows you to create an alias from one domain name to another. This alias can help make third-party services appear as if they are part of your own domain, making their cookies look like first-party cookies. When first-party data collection is enabled using a `CNAME`, all cookies for your domain are sent on requests made to the data collection endpoint.

1. Work with Adobe to create a `CNAME` record for data collection use in your organization. See the [Adobe-managed certificate program](https://experienceleague.adobe.com/en/docs/core-services/interface/data-collection/adobe-managed-cert) for the full process.
1. Enable the **[!UICONTROL First Party ID Cookie]** option in your datastream. This setting tells the Edge Network to refer to the specified cookie when looking up a first-party device ID instead of looking up the value in the identity map. When enabling this setting, you must provide the name of the cookie where the FPID is expected to be stored. See [Create and configure datastreams](/help/datastreams/configure.md#advanced-options) for more information.

   ![Platform UI image showing the datastream configuration highlighting the First Party ID Cookie setting](/help/collection/js/assets/first-party-id-datastreams.png)

### Method 2: Use FPIDs in `identityMap` {#identityMap}

As an alternative to storing the FPID in your own cookie, you can send the FPID to the Edge Network through the identity map.

Below is an example of how to set an FPID in the `identityMap`:

```json
{
  "identityMap": {
    "FPID": [
      {
        "id": "123e4567-e89b-42d3-9456-426614174000",
        "authenticatedState": "ambiguous",
        "primary": true
      }
    ]
  }
}
```

As with other identity types, you can include the FPID with other identities within `identityMap`. The following example includes the FPID with an authenticated CRM ID:

```json
{
  "identityMap": {
    "FPID": [
      {
        "id": "123e4567-e89b-42d3-9456-426614174000",
        "authenticatedState": "ambiguous",
        "primary": false
      }
    ],
    "EMAIL": [
      {
        "id": "user@example.com",
        "authenticatedState": "authenticated",
        "primary": true
      }
    ]
  }
}
```

If the FPID is contained in a cookie being read by the Edge Network when first-party data collection is enabled, capture only the authenticated CRM ID:

```json
{
  "identityMap": {
    "EMAIL": [
      {
        "id": "user@example.com",
        "authenticatedState": "authenticated",
        "primary": true
      }
    ]
  }
}
```

The Edge Network does not use the FPID itself as the primary identity. It derives an ECID from the FPID and, if no other identity in `identityMap` is marked as primary, uses that ECID as the primary identity. This behavior applies whether or not you mark the FPID as `primary`. For example, the Edge Network accepts the following `identityMap`, which has no identity marked as primary, and anchors the event to the ECID derived from the FPID rather than to the email address:

```json
{
  "identityMap": {
    "FPID": [
      {
        "id": "123e4567-e89b-42d3-9456-426614174000",
        "authenticatedState": "ambiguous"
      }
    ],
    "EMAIL": [
      {
        "id": "user@example.com",
        "authenticatedState": "authenticated"
      }
    ]
  }
}
```

To anchor the event to the person instead, mark the person-level identity as primary, as shown in the earlier example that marks `EMAIL` as primary.

## Migrating to FPIDs {#migrating-to-fpid}

If you are migrating to first-party device IDs from a previous implementation, it can be difficult to visualize what the transition might look like at a low level. To help illustrate this process, consider a scenario that involves a customer who has previously visited your site and what impact an FPID migration would have on how that customer is identified in Adobe solutions.

![Diagram showing how a customer's ID values are updated between visits after migrating to FPIDs](/help/collection/js/assets/identity/tracking/visits.png)

| Visit | Description |
| --- | --- |
| First visit | Assume you have not yet started setting the FPID cookie. The ECID contained in the [AMCV cookie](https://experienceleague.adobe.com/docs/id-service/using/intro/cookies.html#section-c55af54828dc4cce89f6118655d694c8) is the identifier used to identify the visitor. |
| Second visit | Rollout of the FPID solution has started. The existing ECID is still present and remains the primary identifier for visitor identification. |
| Third visit | Between the second and third visit, enough time has elapsed that the ECID has been deleted due to browser policy. However, because the FPID was set using a DNS `A` record, the FPID persists. The FPID is now used to seed the ECID, which is written to the end-user device. The user is now considered a new visitor in Adobe Experience Platform and CX Enterprise solutions. |
| Fourth visit | Between the third and fourth visits, enough time has elapsed that the ECID has been deleted due to browser policy. Like the previous visit, the FPID remains due to the manner in which it was set. This time, the same ECID is generated as the previous visit. The user is seen throughout Adobe Experience Platform and CX Enterprise solutions as the same user as the previous visit. |
| Fifth visit | Between the fourth and fifth visits, the end user cleared all the cookies in the browser. A new FPID is generated and used to seed the creation of a new ECID. The user is now considered a new visitor in Adobe Experience Platform and CX Enterprise solutions. |
