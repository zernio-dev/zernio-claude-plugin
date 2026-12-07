---
name: fix-conversion-tracking
description: Fix a website's leaking ad conversion tracking with Zernio. Scans the site with the Conversion Leak Report, installs the Zernio site tag, serves it from the site's own domain, forwards its conversions server-side to each ad network's own pixel, loads the pixels behind the cookie banner, verifies the events arrive, and rescans until each network is server-side verified. Use when the user says their conversions are leaking, ad platforms under-report conversions, they need Meta Conversions API / server-side tracking, or they hand you a Conversion Leak Report fix prompt.
---

# Fix conversion tracking with Zernio

Goal: every ad network the site runs reaches `status: "good"` (server-side verified) in the Conversion Leak Report, with the score higher than at the start.

This skill uses Zernio API v2 (MCP server `https://mcp.zernio.com/v2/mcp`). Each step names a v2 operation. The pinned ones (`list_profiles`, `list_accounts`, `get_job`) are tools of their own; run any other with `call_operation`, passing its `operation_id` and `arguments` (path and query parameters by name, the JSON body as `body`). `search_operations` finds an operation by words. Without the MCP server, call the REST API at `https://api.zernio.com/v2` with `Authorization: Bearer <API key>`; each step names its route. One step has no v2 operation yet and stays on v1 (`https://zernio.com/api/v1`); it says so.

Ask the user before you change production code, deploy, or change an ad account. Never guess an id: read it from a tool result.

## Before you start

- The user needs a Zernio account (https://zernio.com/signup) and the MCP server signed in, or an API key from https://zernio.com/dashboard/api-keys.
- Ad tools need the Ads add-on, included with usage-based billing. A `403` "Ads add-on required" means it is off: tell the user, don't work around it.
- You need write access to the website's code, and the user needs a login to each ad account.

## 1. Scan

`createConversionAudit` with `body: { "url": "https://brand.com" }` (REST: `POST /tracking/audits` with an `Idempotency-Key` header). It answers a job: read it with `get_job` (REST: `GET /jobs/{jobId}`) until `status` is `succeeded`; the report is in `result`. Write down:

- `result.report.score` and `result.report.scoreRange`.
- For each entry of `result.report.platforms` with `browserPixel: true`: `key`, `status`, `serverSideStatus` and `ids` (the pixel or tag ids on the page).

A platform with `status: "good"` is done. The others are the ones to fix. `result.topFixes` lists the fixes in order and `result.fixPrompt` the same findings in prose.

## 2. Pick the profile and connect the ad accounts

1. `list_profiles`, and ask the user which profile the site belongs to when there is more than one.
2. `list_accounts` with that `profileId` and the ads `platform` (`metaads`, `googleads`, `tiktokads`, `linkedinads`, `pinterestads`, `xads`, `redditads`, `microsoftads`, `snapchatads`, `openaiads`). Keep each ads account's `id`. Then `listAdAccounts` with `profileId` (REST: `GET /ad-accounts`) and keep the Zernio `id` of each ad account the site's pixels belong to.
3. For a network with no ads account: `createConnection` (REST: `POST /connections`) with `body: { "platform": "googleads", "profileId": "...", "redirectUrl": "https://zernio.com/dashboard" }` (also `tiktokads`, `redditads`, `microsoftads`, and `xads` with the X account as `accountId`) answers an `authUrl`. Give it to the user to open in their browser, wait until they say it is done, then read the connection with `getConnection` (`connectionId`) until `status` is `connected`. Meta, LinkedIn and Pinterest Ads (`metaads`, `linkedinads`, `pinterestads`) connect from the profile's Facebook or Instagram, LinkedIn or Pinterest account: send its id as `accountId`; a `409` `reconnect_required` names the account the user must reconnect first. Google Analytics 4 is `platform: "googleanalytics"` with a `redirectUrl`; after the login the connection is `awaiting_selection` with `options`: pick the property with the user and send its id in `completeConnection` (`connectionId`, `body: { "optionIds": ["..."] }`). Snapchat connects with its Snap Pixel ID and a Conversions API token (`platform: "snapchatads"`, `pixelId`, `accessToken`), OpenAI Ads with an API key from ChatGPT Ads Manager (`platform: "openaiads"`, `apiKey`): ask the user for them. Then list the accounts again.

## 3. Create the tracking site

First `listTrackingSites` with `profileId` (REST: `GET /tracking/sites`): reuse a site whose `domains` already hold the scanned host.

Otherwise `createTrackingSite` with `body` (the MCP server adds the `Idempotency-Key`; over REST send a fresh UUID and reuse it on a retry):

- Any website: `{ "profileId": "...", "url": "https://brand.com" }`.
- A Shopify, WordPress (WooCommerce), Wix or Webflow store connected to the profile: `{ "profileId": "...", "storeAccountId": "..." }`. Zernio installs the tag through the store's app, so skip step 4. A `409` `store_already_tracked` carries the existing site in `error.details.siteId`.

REST: `POST /tracking/sites` with an `Idempotency-Key` header. The answer is the site: keep its `id` and `install.snippet`.

## 4. Install the tag

In the site's code, before `</head>` on every page (the shared layout or document template):

```html
<script>if (typeof window.zernio !== 'function') window.zernio = function () { (window.zernio.q = window.zernio.q || []).push(arguments); };</script>
<!-- then the site's install.snippet, exactly as returned -->
```

Where the site converts, send the conversion with the same id its pixel uses, so each network counts it once:

```js
const eventId = 'order_' + order.id;
zernio('track', 'Purchase', { eventId, value: order.total, currency: 'USD', orderId: String(order.id) });
fbq('track', 'Purchase', { value: order.total, currency: 'USD' }, { eventID: eventId });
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
4. After the deploy, check the proxy until `proxy.status` is `verified`. This check has no v2 operation yet, so it stays on v1: `POST https://zernio.com/api/v1/tracking-sites/{siteId}/proxy-check` with the API key (on the v1 MCP server, `https://mcp.zernio.com/mcp` until it becomes v2 on March 7, 2027, the tool is `conversions_check_tracking_site_proxy`). `getTrackingSite` shows the latest `proxy.status` and `proxy.checkedAt`.

A Shopify store can do this only when its domain runs through its own Cloudflare zone (the Cloudflare Worker proxy on `store.com/zt/*`). Otherwise skip this step and tell the owner Safari's cap stays.

## 6. Forward to each network's own pixel

`listForwardingRules` with `profileId` first (REST: `GET /tracking/forwarding-rules`): a rule to the right destination may exist already.

For each network to fix, `listTrackingDestinations` with the Zernio `adAccountId` from step 2 (REST: `GET /tracking/destinations?adAccountId=`) and pick the destination that matches the page:

| Network | Destination to pick |
|---|---|
| Meta | The pixel whose `id` equals the id the scan read (`ids`) |
| TikTok | `pixel:<code>` for the pixel code the scan read, not an Offline Event Set |
| Google Ads | A conversion action per conversion you send, in the account behind the page's `AW-` tag (create one with `createTrackingDestination`, `body: { "adAccountId": "...", "name": "...", "type": "Purchase" }`, if none fits) |
| Google Analytics 4 | The `G-...` measurement id the scan read, as `destinationId` with the Google Analytics account (from `list_accounts`) as `accountId`; `listTrackingDestinations` does not list it. On a page that also runs an `AW-` tag, only a Google Ads rule verifies the network |
| LinkedIn | A conversion rule per conversion you send |
| Others | The pixel the page runs |

Then `createForwardingRule` with `body: { "profileId": "...", "accountId": "<ads account id>", "destinationId": "...", "sources": ["web"] }` (REST: `POST /tracking/forwarding-rules`). For Google Ads and LinkedIn add `eventNames`, such as `["Purchase"]`, one rule per conversion action. A `409` means the rule exists: keep it.

If the destination the page runs is not in the list, the ads account the user connected doesn't own that pixel: ask them to connect the one that does. Never forward to another pixel; the rescan would not verify it, and the network would count the conversions on a pixel the site does not use.

## 7. Load the pixels behind the banner

Do this when the scan shows pixels firing before consent, or no Google Consent Mode v2.

`updateTrackingSite` with `siteId` and `body` holding the site's `pixels`, one per pixel id the scan read, and `consentModeBridge: true`:

```json
{ "pixels": [{ "platform": "meta", "id": "1234567890123456" }, { "platform": "google", "id": "G-TEST1234" }], "consentModeBridge": true }
```

`platform` is `meta`, `google` (`AW-` or `G-` ids), `tiktok`, `linkedin`, `pinterest`, `snapchat`, `reddit`, `x` or `microsoft`. The list replaces the one before.

Then remove the hand-installed copies of those pixels from the page code, Tag Manager and store apps, so each loads once, through the tag. Show the user the diff first.

In the EEA, UK and Switzerland the tag loads them only after the cookie banner grants consent. Visitors who decline stay untracked: nothing recovers their conversions. See https://docs.zernio.com/products/server-side-tracking/pixels.

## 8. Verify the events arrive

After the deploy, ask the user to open the site in a normal browser, accept cookies, and make one test conversion. Headless browsers are flagged as bots and their conversions are never stored or forwarded, so a headless test proves nothing.

1. `getTrackingSite` with `siteId` (REST: `GET /tracking/sites/{siteId}`): `setup.status` turns `ready` with the first real visit. Still `pending`: the snippet is not on the live page, or no real browser loaded it yet.
2. `listTrackingEvents` with `profileId` and `source: "web"` (REST: `GET /tracking/events`): the test conversion is listed, with one delivery per network and `status: "sent"`. None listed: no ad storage consent, or the page's host is not in the site's `domains` (`updateTrackingSite`).
3. `getTrackingEvent` with the event's `eventId` and `profileId` shows the platform's error for a failed delivery. `getEventsOverview` with `profileId` (REST: `GET /metrics/events/overview`) shows each rule's `sentToday` and `lastError`.

Tell the user where to see it on each platform too: Meta Events Manager (events received from Server, about 20 minutes), TikTok Events Manager (about 30 minutes), Google Ads conversion diagnostics (hours).

## 9. Rescan

`createConversionAudit` again, then `get_job`. A network turns `status: "good"` with `serverSideVerified: true` once the site's events reached that network's destination in the last 7 days; Meta, TikTok and GA4 also need it to be the pixel or measurement id on the page. Report the old and new score and each network's status.

A network still at `status: "warn"` with `serverSideStatus: "likely"` and `relayedBy: "zernio-tag"` means the tag is on the page but no matching delivery was found: recheck step 6 (the destination id must equal the page's id) and step 8. Without `relayedBy`, the scan also sees another server-side tool (such as a server Tag Manager container) and cannot verify the Zernio tag alone: tell the user, don't loop.

## How the scan credits it

- On a page whose Zernio tag runs the Consent Mode bridge, the scan passes Consent Mode.
- When every pixel on the page is one the tag loads, and the scan observed no consent timing of its own, it marks the pixels as waiting for consent by the tag's settings, not as observed. What a browser in those countries observes always wins.

## If it fails

- `proxy.status` is `unsigned`: the proxy reaches Zernio without a valid signature. Set the current `proxy.secret` in the proxy and redeploy, then check again.
- `proxy.status` is `unreachable`: the proxy is not deployed, or forwards another path. Open `https://<domain>/zt/z.js` to check.

## What this does not do

- It forwards the site's browser conversions server-side. Conversions that only your backend knows (renewals, offline sales, CRM stages) go to `POST /tracking/events` (`createTrackingEvents`) with the same `eventId` the browser used; see https://docs.zernio.com/products/conversions-api.
- It cannot see or change an ad network's own settings beyond the pixel and conversion actions above.

Full guide: https://docs.zernio.com/products/server-side-tracking/fix-with-agent
