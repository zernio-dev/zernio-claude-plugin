---
name: fix-conversion-tracking
description: Fix a website's leaking ad conversion tracking with Zernio. Scans the site with the Conversion Leak Report, installs the Zernio site tag, serves it from the site's own domain, forwards its conversions server-side to each ad network's own pixel, loads the pixels behind the cookie banner, verifies the events arrive, and rescans until each network is server-side verified. Use when the user says their conversions are leaking, ad platforms under-report conversions, they need Meta Conversions API / server-side tracking, or they hand you a Conversion Leak Report fix prompt.
---

# Fix conversion tracking with Zernio

Goal: every ad network the site runs reaches `status: "good"` (server-side verified) in the Conversion Leak Report, with the score higher than at the start.

This skill uses Zernio API v2 (MCP server `https://mcp.zernio.com/v2/mcp`). Each step names a v2 operation. The pinned ones (`list_profiles`, `list_accounts`, `get_job`) are tools of their own; run any other with `call_operation`, passing its `operation_id` and `arguments` (path and query parameters by name, the JSON body as `body`). `search_operations` finds an operation by words. Without the MCP server, call the REST API at `https://api.zernio.com/v2` with `Authorization: Bearer <API key>`; each step names its route.

Ask the user before you change production code, deploy, or change an ad account. Never guess an id: read it from a tool result.

## Before you start

- The user needs a Zernio account (https://zernio.com/signup) and the MCP server signed in, or an API key from https://zernio.com/dashboard/api-keys.
- Ad tools need the Ads add-on, included with usage-based billing. A `403` "Ads add-on required" means it is off: tell the user, don't work around it.
- You need write access to the website's code, and the user needs a login to each ad account.

## 1. Scan

Run `createConversionAudit` with `body: { "url": "https://brand.com" }` (REST `POST /tracking/audits` with an `Idempotency-Key` header). Pass the returned `id` as `jobId` to `get_job` (REST `GET /jobs/{jobId}`). Poll until `status` is `succeeded` or `failed`. On failure, stop and read `errors`. On success, record the following fields.

- `result.report.score` and `result.report.grade`.
- For each entry of `result.report.platforms` with `browserPixel: true`: `key`, `status`, `serverSide` and `note`. Match the network by `key` in `result.networks` and check `setup`. Confirm pixel IDs in the page or tag manager before selecting a destination.

Start with `result.topFixes` in order. A platform with `status: "warn"` needs server-side delivery. Leave `good` platforms alone. If `result.report.visibility` is `limited`, confirm the setup with the owner before changing it. The scan also provides a written guide in `result.fixPrompt`.

## 2. Pick the profile and connect the ad accounts

1. Run `list_profiles` (REST `GET /profiles`). Ask the user which profile owns the site if there are several. Use the selected row's `id` in `data` as `profileId`.
2. Run `list_accounts` (REST `GET /accounts`) with `profileId` and the relevant `platform` below. Use the connected account's `id` in `data` as `accountId` for forwarding.
3. For a missing account, use `createConnection` (REST `POST /connections`) with the profile and platform.

   - For Google Ads, use `body: { "platform": "googleads", "profileId": "...", "redirectUrl": "https://zernio.com/dashboard" }`. This also works for `tiktokads`, `redditads` and `microsoftads`. For `xads`, include the profile's X account ID as `accountId`.
   - For `metaads`, `linkedinads` or `pinterestads`, send the corresponding posting account's ID as `accountId` and omit `redirectUrl`. On `409 reconnect_required`, have the user reconnect that account.
   - For Google Analytics 4 (`googleanalytics`), omit `redirectUrl` so the user can choose the property on Zernio. If your app handles selection, set `redirectUrl` to its callback. On `awaiting_selection`, require the callback's `completionToken` in the same session before showing options. Send `body: { "optionIds": ["..."], "completionToken": "..." }` using the selected `options[].id` and that value with `completeConnection` (REST `POST /connections/{connectionId}/complete`).
   - For Snapchat (`snapchatads`) or OpenAI Ads (`openaiads`), have the user enter credentials through the dashboard, never in chat.

4. On `awaiting_authorization`, have the user open `authUrl`. Pass the `id` from `createConnection` as `connectionId` to `getConnection` (REST `GET /connections/{connectionId}`). Stop on `failed` or `expired`. Once connected, run `list_accounts` again to get the account ID.
5. For Meta, Google Ads, LinkedIn and Pinterest, run `listAdAccounts` (REST `GET /ad-accounts`) with `profileId` and the connected account ID as `connectionId`. Save the matching row's `id` as `adAccountId`.

## 3. Create the tracking site

First `listTrackingSites` with `profileId` (REST: `GET /tracking/sites`): reuse a site whose `domains` already hold the scanned host.

Otherwise `createTrackingSite` with `body` (the MCP server adds the `Idempotency-Key`; over REST send a fresh UUID and reuse it on a retry):

- Any website: `{ "profileId": "...", "url": "https://brand.com" }`.
- A Shopify, WordPress (WooCommerce), Wix or Webflow store connected to the profile: `{ "profileId": "...", "storeAccountId": "..." }`. Use the store's ID from `list_accounts`. Zernio installs the tag through the store's app, so skip step 4. A `409` `store_already_tracked` carries the existing site in `error.details.siteId`.

Over REST, use `POST /tracking/sites` with an `Idempotency-Key` header. Save the site's `id` as `siteId` and keep `install.snippet`.

## 4. Install the tag

In the site's code, before `</head>` on every page (the shared layout or document template):

```html
<script>if (typeof window.zernio !== 'function') window.zernio = function () { (window.zernio.q = window.zernio.q || []).push(arguments); };</script>
<!-- then the site's install.snippet, exactly as returned -->
```

For a new purchase integration, use the order number for both IDs. If a browser pixel already sends an event ID, reuse that ID for the same purchase. This example assumes your checkout provides `order.id` and a numeric `order.total` in USD. Keep the last line only for a separately installed Meta pixel with consent. Remove it if Zernio loads that pixel in step 7.

```js
const eventId = String(order.id);
zernio('track', 'Purchase', { eventId, value: order.total, currency: 'USD', orderId: eventId });
if (typeof fbq === 'function') fbq('track', 'Purchase', { value: order.total, currency: 'USD' }, { eventID: eventId });
```

- Conversions are `Purchase`, `Lead`, `CompleteRegistration`, `Subscribe`, `StartTrial`, `SubmitApplication`, `Schedule` and `Contact`. Only these are stored and sent to Google Ads and LinkedIn.
- GA4 and Elevar ecommerce events the site already pushes to `dataLayer` (`purchase`, `generate_lead`, `sign_up`...) are read without code: don't send them twice.
- After a form or login, `zernio('identify', { email, phone, externalId })` raises match quality. LinkedIn drops events without an email, an external id or its click id.
- The tag reads the site's cookie banner and, with the site's `consentModeBridge` on (the default for new sites), writes the banner's answer into Google Consent Mode v2. Without ad storage consent nothing is forwarded: don't bypass the banner.
- A Content Security Policy must allow `edge.zernio-edge.com` in `script-src` and `connect-src`.

Show the user the diff, and deploy only when they agree.

## 5. Serve the tag from the site

Do this when the scan shows cookies Safari cuts to 7 days. A path of the site itself, forwarded to Zernio, sets the cookies from the site's own server, which Safari keeps.

1. `updateTrackingSite` with `siteId` and `body: { "proxyPath": "/zt" }` (REST: `PATCH /tracking/sites/{siteId}`), using a path the site does not serve pages on. Keep the site's `siteKey` and `proxy.secret`.
2. Add the ready-made proxy for the site's platform (Next.js, Vercel, Cloudflare Workers, Netlify, nginx, WordPress) from https://docs.zernio.com/products/server-side-tracking/own-domain-path, with `ZERNIO_SITE_KEY` and `ZERNIO_PROXY_SECRET` set to those two values. A plain rewrite rule is not enough: it cannot sign the request.
3. Replace the tag with the new `install.snippet`, which loads from the site's own path.
4. After the deploy, call `createTrackingSiteCheck` with `siteId` and `body: { "kind": "proxy" }` (REST: `POST /tracking/sites/{siteId}/checks`) and read `site.proxy.status` in the response. Continue when it is `verified`. `getTrackingSite` shows the latest `proxy.status` and `proxy.checkedAt`.

A Shopify store can do this only when its domain runs through its own Cloudflare zone (the Cloudflare Worker proxy on `store.com/zt/*`). Otherwise skip this step and tell the owner Safari's cap stays.

## 6. Forward to each network's own pixel

`listForwardingRules` with `profileId` first (REST: `GET /tracking/forwarding-rules`): a rule to the right destination may exist already.

Run `listTrackingDestinations` (REST `GET /tracking/destinations`). For Meta, Google Ads, LinkedIn and Pinterest, pass `adAccountId` and the connected account ID as `connectionId`. For other networks, including TikTok and Google Analytics, pass the connected account ID as `accountId` instead. Follow `pagination.nextCursor` with `cursor` if needed. Use the matching row's `id` as `destinationId`.

| Network | Destination to pick |
|---|---|
| Meta | The pixel whose `id` equals the pixel ID confirmed on the page |
| TikTok | `pixel:<code>` for the pixel confirmed on the page |
| Google Ads | An `active` conversion action in the account behind the page's `AW-` tag. Use the full `customers/{customerId}/conversionActions/{id}` ID. If needed, use `createTrackingDestination` (REST `POST /tracking/destinations`) with `body: { "adAccountId": "...", "name": "...", "type": "Purchase" }` and use the returned `id`. Add `connectionId` if several logins reach the account. |
| Google Analytics 4 | The stream matching the page's `G-` measurement ID. Skip the rule if the browser already sends the same event there to avoid duplicates. GA4 alone cannot verify an `AW-` tag. |
| LinkedIn | A rule with `conversionMethod: "CONVERSIONS_API"` for each conversion |
| Pinterest | The ad account itself |
| Others | The matching destination for the site's pixel, event or goal |

Then `createForwardingRule` with `body: { "profileId": "...", "accountId": "<account id from list_accounts>", "destinationId": "...", "sources": ["web"] }` (REST: `POST /tracking/forwarding-rules`). For Google Ads and LinkedIn add `eventNames`, such as `["Purchase"]`, one rule per conversion action. On `409 invalid_resource_state` with `error.details.ruleId`, check the existing rule's destination and filters before reusing it. Resolve other errors before continuing.

If you cannot find the right destination, confirm the account and permissions with the user. Never substitute another pixel.

## 7. Load the pixels behind the banner

Do this when the scan shows pixels firing before consent, or no Google Consent Mode v2.

`updateTrackingSite` with `siteId` and `body` holding the site's `pixels`, one per pixel ID confirmed on the page or in Tag Manager, and `consentModeBridge: true`. Replace the sample IDs with your own.

```json
{ "pixels": [{ "platform": "meta", "id": "1234567890123456" }, { "platform": "google", "id": "G-TEST1234" }], "consentModeBridge": true }
```

`platform` is `meta`, `google` (`AW-` or `G-` ids), `tiktok`, `linkedin`, `pinterest`, `snapchat`, `reddit`, `x` or `microsoft`. The list replaces the one before.

Then remove the hand-installed copies of those pixels from the page code, Tag Manager and store apps, so each loads once, through the tag. Show the user the diff first.

In the EEA, UK and Switzerland the tag loads them only after the cookie banner grants consent. Visitors who decline stay untracked: nothing recovers their conversions. See https://docs.zernio.com/products/server-side-tracking/pixels.

## 8. Verify the events arrive

After the deploy, ask the user to open the site in a normal browser, accept cookies, and make one test conversion. Headless browsers are flagged as bots and their conversions are never stored or forwarded, so a headless test proves nothing.

1. `getTrackingSite` with `siteId` (REST: `GET /tracking/sites/{siteId}`): `setup.status` becomes `ready` when the install checks pass. If it stays `pending`, inspect `checks` and confirm a real browser loaded the tag.
2. Run `listTrackingEvents` with `profileId` and `source: "web"` (REST `GET /tracking/events`). Find the test event in `data` and check for `status: "sent"` in `deliveries` for each expected destination. If the event is missing, check consent and the site's `domains`.
3. Run `getTrackingEvent` with the row's `eventId` and `profileId` (REST `GET /tracking/events/{eventId}`). Read `deliveries[].error` for failures. Run `getEventsOverview` with `profileId` (REST `GET /metrics/events/overview`) for `sentToday` and `lastError` in `data.platforms[]`.

Tell the user where to see it on each platform too: Meta Events Manager (events received from Server, about 20 minutes), TikTok Events Manager (about 30 minutes), Google Ads conversion diagnostics (hours).

## 9. Rescan

Run `createConversionAudit` again, then read the finished job with `get_job`. Look for `setup: "verified"` in `result.networks` and `status: "good"` in `result.report.platforms`. Report the old and new scores and each network's status.

For `setup: "likely"`, double-check the destination ID in step 6 and the delivery in step 8. A limited scan may miss pixels loaded by a tag manager.

## How the scan credits it

- On a page whose Zernio tag runs the Consent Mode bridge, the scan passes Consent Mode.
- When every pixel on the page is one the tag loads, and the scan observed no consent timing of its own, it marks the pixels as waiting for consent by the tag's settings, not as observed. What a browser in those countries observes always wins.

## If it fails

- `proxy.status` is `unsigned`: the proxy reaches Zernio without a valid signature. Set the current `proxy.secret` in the proxy and redeploy, then check again.
- `proxy.status` is `unreachable`: the proxy is not deployed, or forwards another path. Open `https://<domain>/zt/z.js` to check.

## What this does not do

- It forwards the site's browser conversions server-side. Conversions that only your backend knows (renewals, offline sales, CRM stages) go to `POST /tracking/events` (`createTrackingEvents`) with an `Idempotency-Key` header. Send `profileId` and an `events` array. Rules limited to `web` skip API events. Each event needs `eventName`, `eventTime` in Unix seconds, `eventId` and `user`. Reuse `eventId` on retries and for the browser copy of the same event. See https://docs.zernio.com/products/conversions-api.
- It cannot see or change an ad network's own settings beyond the pixel and conversion actions above.

Full guide: https://docs.zernio.com/products/server-side-tracking/fix-with-agent
