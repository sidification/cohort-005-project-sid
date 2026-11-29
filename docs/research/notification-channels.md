# Notification channels for Cadence: email, hosted inbox, browser push

**Date checked:** 2026-11-29. Pricing and package versions were read from vendor pages and the npm registry on that date. They change often, so check them again before deciding.

**Answers:** GitHub issue #4 on the `origin` repo (part of map issue #3). The decision itself belongs to ticket #6 and a human makes it. This document compares options and does **not** recommend one.

**Constraint assumed:** Cadence is a single-process React Router 8 app (Node, TypeScript) on one SQLite file through better-sqlite3 and Drizzle. It has no queue, no worker, no Redis and no websocket server. The map issue cites "ADR 0006" for this, but that ADR isn't in the repo yet. Expected volume is hundreds to low thousands of Notifications per month: an Instructor is notified of new Comments on their lessons, and a Student is notified of Replies to their Comments.

## Summary

There are three families of channel, plus a zero-provider baseline.

- **Transactional email (Postmark, Resend, Amazon SES).** Each is a single HTTPS API call from the server. That fits a single process, and no worker or websocket is needed. All three require you to verify a sending domain with DNS records (DKIM, SPF/Return-Path, DMARC alignment), and Postmark and SES also gate new accounts behind a review or sandbox. At Cadence's volume, the free tiers are 100/month (Postmark), 3,000/month capped at 100/day (Resend), and AWS credits with $0.10 per 1,000 emails after that (SES).
- **Hosted notification services (Knock, Novu, MagicBell).** These provide an in-app inbox (drop-in React components with real-time updates) and fan out to email or push providers you configure. They add a server SDK, a client component with its own socket, and a server-signed user token (JWT or HMAC). Their free tiers (10,000 messages, 10,000 workflow runs and 1,000 deliveries per month) cover most or all of Cadence's volume.
- **Browser push (Web Push API with VAPID and the `web-push` npm library).** There is no vendor and no cost. In return, Cadence must ship a service worker, store push subscriptions in SQLite, and serve over HTTPS (localhost is exempt). On iOS and iPadOS, push only works for a web app that has been added to the Home Screen (16.4+).
- **Baseline: a `notifications` table in Cadence's own SQLite.** It needs no provider, no DNS and no keys. It only reaches users while they are on the site, unless it is combined with one of the channels above.

---

## 1. Email providers

### Postmark

- **Pricing:** The free tier is "$0.00/mo", described as "Test your integration with 100 emails/month", with no overages allowed. The lowest paid plan is Basic at "$15.00/mo", "Starting at 10,000 emails/month", with "Extra emails @ $1.80 / 1,000". Pro ($16.50/mo) and Platform ($18.00/mo) start at the same volume. Postmark separates transactional and marketing mail into Message Streams. ([pricing](https://postmarkapp.com/pricing))
- **Node SDK:** [`postmark`](https://github.com/ActiveCampaign/postmark.js), version 5.1.1, published 2026-11-10 ([npm registry](https://registry.npmjs.org/postmark)). Types are bundled and the license is MIT. The README says "The 4.x line receives no further fixes; upgrade to 5.x" and requires Node v18.0.0 or later.
- **Single-process fit:** You call the REST API from a route action or server function. Webhooks (bounces, deliveries) are optional and would need a public route. No worker or websocket is needed. Sending inline makes the request wait on a network call. Without a queue, a failed send is either retried inline or lost, unless Cadence records it, for example in a SQLite row.
- **Setup:** New accounts are reviewed by hand. Until a new account is approved, it "won't be able to send to any email address outside the domains you've added and verified"; reviews are "completed in less than 24 hours on weekdays" ([approval](https://postmarkapp.com/support/article/1084-how-does-the-account-approval-process-work)). There are two ways to authorize a From address. A Sender Signature covers a single address, and DKIM is optional for it. Domain Verification requires "a DKIM record", and a custom Return-Path is set up as a CNAME to `pm.mtasv.net`, which lets mail "pass DMARC's more strict SPF alignment requirements" ([getting started](https://postmarkapp.com/support/article/1002-getting-started-with-postmark)).
- **Local testing:**
  - The `POSTMARK_API_TEST` server token validates a request without delivering it ([API overview](https://postmarkapp.com/developer/api/overview)). Such messages "don't appear in Activity" and can't simulate bounces ([testing article](https://postmarkapp.com/support/article/1213-best-practices-for-testing-your-emails-through-postmark)).
  - `test@blackhole.postmarkapp.com` is dropped but shows in Activity, and each send counts toward the monthly limit.
  - Addresses at `bounce-testing.postmarkapp.com` generate fake bounces: `hardbounce@`, `softbounce@`, `blocked@` and `spamnotification@`.
  - Sandbox Servers exercise bounces and webhooks without real recipients, but they "count towards your monthly sending volume" ([sandbox mode](https://postmarkapp.com/developer/user-guide/sandbox-mode)).

### Resend

- **Pricing:** The free tier is 3,000 emails/month; "The Free plan is limited to 100 emails per day", and it allows 3 domains. Pro costs $20/mo for 50,000 emails/month, with overage at $0.90 per 1,000 if pay-as-you-go is enabled. ([pricing](https://resend.com/pricing))
- **Node SDK:** [`resend`](https://github.com/resend/resend-node), version 6.41.0, published 2026-11-27 ([npm registry](https://registry.npmjs.org/resend)). Types are bundled and the license is MIT. Usage is `resend.emails.send({from, to, subject, html})`, which returns `{ data, error }` ([Node guide](https://resend.com/docs/send-with-nodejs)).
- **Single-process fit:** Like Postmark, a send is one HTTPS call, and webhooks are optional.
- **Setup:** "You must add and verify at least one domain to send emails with Resend" ([domains](https://resend.com/docs/dashboard/domains/introduction)). The DNS records are:
  - a DKIM TXT record at `resend._domainkey.<domain>`
  - SPF as a TXT and an MX record on the `send` subdomain; "Domains created after August 2026 may instead show CNAME records" ([verification troubleshooting](https://resend.com/docs/knowledge-base/what-if-my-domain-is-not-verifying))

  The docs present DMARC as a step after verification. The shared `resend.dev` sender "can only send emails to the email address associated with your Resend account" ([403 article](https://resend.com/docs/knowledge-base/403-error-resend-dev-domain)).
- **Local testing:** Three test addresses simulate events: `delivered@resend.dev`, `bounced@resend.dev` (SMTP 550 5.1.1) and `complained@resend.dev`. They accept `+label` suffixes. The docs advise using these "rather than fake addresses", and test emails "still count against your account's sending quota" ([test emails](https://resend.com/docs/dashboard/emails/send-test-emails)). The Node guide also lists `suppressed@resend.dev` ([Node guide](https://resend.com/docs/send-with-nodejs)).

### Amazon SES

- **Pricing:** À la carte outbound email costs $0.10 per 1,000 emails, and attachments cost an extra $0.12 per GB. Optional extras include Virtual Deliverability Manager at $0.07 per 1,000 and a standard dedicated IP at $24.95 per IP per month. On free use, the page says "New AWS customers will receive up to $200 in AWS Free Tier credits"; the free plan lasts 6 months, and credits must be used within 12 months. ([pricing](https://aws.amazon.com/ses/pricing/)) At Cadence's volume, the à la carte rate works out to cents per month.
- **Node SDK:** `@aws-sdk/client-sesv2` (part of AWS SDK for JavaScript v3), version 3.1179.0, published 2026-11-27 ([npm registry](https://registry.npmjs.org/@aws-sdk/client-sesv2)). Types are bundled and the license is Apache-2.0. The npm website returned 403 to the fetcher, so these figures come from the registry API. SES also has an SMTP interface, so a generic SMTP client such as `nodemailer` (10.6.1, [registry](https://registry.npmjs.org/nodemailer)) works too.
- **Single-process fit:** A send is one API call. Bounce and complaint events go through SNS topics or configuration sets, and are optional. You also need AWS credentials (IAM) on the server.
- **Setup:**
  - **Sandbox:** All new accounts start in the sandbox, separately in each Region. In the sandbox you can only send to verified addresses or the mailbox simulator, with a maximum of 200 messages per 24 hours and 1 message per second. To leave the sandbox you request production access ([production access](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html)).
  - **Identities:** An identity is either an email address or a domain. A verified domain covers all of its addresses and subdomains ([identities](https://docs.aws.amazon.com/ses/latest/dg/creating-identities.html)). Easy DKIM adds a 2048-bit key and requires DNS changes, which can be automatic with Route 53 ([Easy DKIM](https://docs.aws.amazon.com/ses/latest/dg/send-email-authentication-dkim-easy.html)).
  - **DMARC:** DMARC requires alignment through SPF (with a custom MAIL FROM domain) or DKIM ([DMARC](https://docs.aws.amazon.com/ses/latest/dg/send-email-authentication-dmarc.html)).
- **Local testing:** The mailbox simulator has these addresses: `success@`, `bounce@`, `ooto@`, `complaint@` and `suppressionlist@simulator.amazonses.com`, and it supports `+label`. Simulator sends "do not count toward your sending quota or your bounce and complaint rates", but "we bill you the same amount" as for real sends. The simulator works while the account is still in the sandbox. ([simulator](https://docs.aws.amazon.com/ses/latest/dg/send-an-email-from-console.html))

### Provider-agnostic local testing: Mailpit

[Mailpit](https://github.com/axllent/mailpit) is "a small, fast, low memory, zero-dependency, multi-platform email testing tool & API for developers". It runs a local SMTP server on port 1025 with a web UI on port 8025, offers "A REST API for integration testing", and installs with `brew install mailpit`, Docker or static binaries. It catches mail only from code that sends over SMTP, such as nodemailer, or SES and Postmark through their SMTP interfaces. Calls made through a vendor's HTTP SDK need that vendor's test mode instead, or an adapter in Cadence that switches transport in development.

---

## 2. Hosted in-app inbox and notification services

All three follow the same pattern. The server triggers a workflow or message through an SDK, and the vendor stores the messages. A React component, fed in real time over the vendor's socket, renders the inbox, and the server signs a token so that a browser can only read its own user's feed. For email or push, the vendor sends through a provider you connect, such as one of the email providers above.

### Knock

- **Pricing:** The free tier covers "up to 10,000" messages per month. Starter costs "$ 250/ month + additional usage", which includes 50,000 messages and then "$0.005/ea". A message is "one delivery to one user on one channel", so one in-app message plus one email counts as 2. The free plan includes the Feed API and unlimited "Feeds per recipient". ([pricing](https://knock.app/pricing))
- **SDKs:**
  - [`@knocklabs/node`](https://github.com/knocklabs/knock-node): version 1.41.1, published 2026-11-10, Apache-2.0 ([registry](https://registry.npmjs.org/@knocklabs/node)). It is generated with Stainless and supports "TypeScript >= 4.9".
  - `@knocklabs/react`: version 0.15.1, published 2026-11-06 ([registry](https://registry.npmjs.org/@knocklabs/react)). It is still pre-1.0.
- **Single-process fit:** The server needs nothing beyond outbound API calls. In the client, `KnockFeedProvider` and `NotificationFeedPopover` use "socket connections" to Knock, so the Content Security Policy may need Knock's websocket hosts ([feed docs](https://docs.knock.app/in-app-ui/react/feed)). By default "Knock feeds are accessible to anyone who has the feed ID", so production needs enhanced security mode. In that mode the server signs a per-user JWT with RS256 (`sub` = user ID) using a private key from the dashboard, and refreshes it before it expires ([security](https://docs.knock.app/in-app-ui/security-and-authentication)). Cadence would also need to sync users (Instructor and Student IDs) to Knock.
- **Setup:** Domain setup is needed only if you add an email channel, and it happens with that email provider.
- **Local testing:** Knock has separate development and production environments, with isolated data and separate API keys ([environments](https://docs.knock.app/concepts/environments)). Sandbox mode, in the test runner or through `settings.sandbox_mode` on the API, "generates and previews the messages without delivering them to the underlying providers" ([testing workflows](https://docs.knock.app/send-notifications/testing-workflows)).

### Novu

- **Pricing:** The free tier is $0/month for 10,000 workflow runs per month. Pro starts at $30/month (30,000+ runs) and Team at $250/month (250,000+). The pricing page lists self-hosting as an Enterprise option ([pricing](https://novu.co/pricing)). The repo is open core: MIT, except for an `enterprise` folder that is commercially licensed ([GitHub](https://github.com/novuhq/novu)). Self-hosting needs MongoDB, Redis and worker services; a single-VM setup takes 4 vCPU and 8 GB RAM ([self-hosting](https://docs.novu.co/community/self-hosting-novu/overview)). That conflicts with Cadence's no-Redis, no-worker constraint, so Novu Cloud is the realistic form.
- **SDKs:**
  - [`@novu/api`](https://github.com/novuhq/novu-ts): version 3.21.0, published 2026-11-23 ([registry](https://registry.npmjs.org/@novu/api)). The README says "This SDK is in beta".
  - The older `@novu/node` is deprecated: "March 20, 2025 marks the end of support for @novu/node" ([registry](https://registry.npmjs.org/@novu/node)).
  - Client package: `@novu/react` 3.21.0, which needs React 18 or later ([Inbox](https://docs.novu.co/platform/inbox/overview)).
- **Single-process fit:** The server makes outbound trigger calls. The client `<Inbox />` keeps a real-time unread count; the page doesn't name the transport. In production, HMAC must be enabled: "If HMAC encryption is active ... and subscriberHash is not provided, the Inbox will not load". The server computes `HMAC-SHA256(secretKey, subscriberId)` ([production prep](https://docs.novu.co/platform/inbox/prepare-for-production)). Novu's code-first "Framework" can also expose a Bridge Endpoint from Cadence, which Novu Cloud calls, so that would need a public route.
- **Setup:** Domain setup is needed only for the email providers you connect.
- **Local testing:** Development and production environments have separate keys and subscribers ([environments](https://docs.novu.co/platform/developer/environments)). `npx novu@latest dev` opens a Local environment through a tunnel to your Bridge Endpoint. The tunnel URL "must be publicly reachable" ([local studio](https://docs.novu.co/framework/studio)).

### MagicBell

- **Pricing:** The Builder plan costs "$0 /month" for "1,000 Deliveries/mo.". Startup costs "$249 /month" for "50,000 Deliveries/mo." plus "$0.0025 per additional Delivery". In-app counts as a delivery channel. The page doesn't say explicitly whether web push is in the free plan ("All integrations" is listed). ([pricing](https://www.magicbell.com/pricing)) The 1,000 free deliveries may be below Cadence's upper estimate.
- **SDKs:**
  - React: `@magicbell/react` 1.14.0, published 2026-07-29 ([registry](https://registry.npmjs.org/@magicbell/react)). Its components are `Inbox`, `FloatingInbox`, `WebPushButton` and `UserPreferences`, and it needs "a User JWT" generated on your server ([React docs](https://www.magicbell.com/docs/libraries/magicbell-react)).
  - Browser and Node client: `magicbell-js` 2.0.1, published 2026-11-26 ([registry](https://registry.npmjs.org/magicbell-js); [docs](https://www.magicbell.com/docs/libraries/magicbell-js)). The registry manifest declares no `types` field.
  - The older `magicbell` (4.5.1) and `@magicbell/magicbell-react` (11.5.1) packages still exist on npm. Which ones are current is not stated on the pages fetched.
- **Single-process fit:** The pattern matches the other two: outbound calls from the server, a client component and a server-signed JWT. MagicBell also offers web push through `WebPushButton`.
- **Setup and local testing:** The docs index lists "Web Push", a "Push Notification Test Toolkit" and "Developer Tools" ([docs](https://www.magicbell.com/docs)). Their detail pages returned 404 when fetched (`/docs/channels/web-push` and `/docs/web-push-notifications`), so the real-time transport, the test mode and the push setup details are **unverified**.

---

## 3. Browser push (Web Push API, VAPID, `web-push`)

- **Cost:** No vendor is involved. Browser push services (Mozilla, Google and Apple) deliver the messages. On Firefox, push quotas exempt messages that show a notification, and the MDN page says "In Chrome there are no limits" ([MDN Push API](https://developer.mozilla.org/en-US/docs/Web/API/Push_API)).
- **How it works:**
  - The app "has to have an active service worker". It calls `PushManager.subscribe()`, which returns an endpoint and encryption keys that the server must store. MDN warns that the endpoint "needs to be kept secret" and that CSRF protection is "vitally important" ([MDN Push API](https://developer.mozilla.org/en-US/docs/Web/API/Push_API)).
  - `applicationServerKey` is the VAPID public key (ECDSA P-256), and Chrome and Edge require `userVisibleOnly: true`. Calls to `subscribe()` "should be done in response to a user gesture", which Firefox has enforced since version 72. The feature is secure-context (HTTPS) only ([MDN subscribe](https://developer.mozilla.org/en-US/docs/Web/API/PushManager/subscribe)).
  - VAPID is defined in [RFC 8292](https://datatracker.ietf.org/doc/html/rfc8292): the server signs a JWT so the push service can identify it.
- **Node library:** [`web-push`](https://github.com/web-push-libs/web-push), version 4.0.0, published 2026-11-06 ([registry](https://registry.npmjs.org/web-push)). It is MPL-2.0, requires Node >= 16, and moved to ESM in v4 ([releases](https://github.com/web-push-libs/web-push/releases)). Its API is `generateVAPIDKeys()` (or the CLI `web-push generate-vapid-keys`) and `sendNotification(subscription, payload, {vapidDetails, TTL, urgency, topic})`. Rejections expose `statusCode`. The package bundles no types; `@types/web-push` is at 3.6.4 (2024-10-22), so it predates v4 ([registry](https://registry.npmjs.org/@types/web-push)). The README doesn't describe pruning expired subscriptions; the app would act on the `statusCode` itself.
- **Single-process fit:** This option needs the most work inside Cadence:
  - a service worker file in `public/`
  - a `push_subscriptions` table in SQLite (one user can have many subscriptions)
  - a subscribe/unsubscribe route
  - a server-side call to `sendNotification` for each subscription

  It needs no worker and no websocket. Keys are generated once and stored as environment secrets.
- **Safari and iOS constraints:**
  - Safari 16 on macOS Ventura supports standards-based Web Push, with no Apple Developer Program membership needed ([WebKit: Meet Web Push](https://webkit.org/blog/12945/meet-web-push/)).
  - On iOS and iPadOS 16.4+, Web Push works only for "A web app that has been added to the Home Screen", and the permission request must come "in response to direct user interaction" ([WebKit: iOS 16.4](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)). In practice, Cadence would need a web app manifest, and most iPhone users would never receive push unless they install the app to the Home Screen.
  - MDN rates the Push API "Baseline: Widely available ... since March 2023".
- **Setup:** HTTPS in production, a VAPID key pair, and a `mailto:` or URL subject for VAPID. No DNS or domain verification is needed.
- **Local testing:** "browsers also treat `http://localhost` as a secure context", so service workers run locally without TLS ([MDN Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API); [Secure contexts](https://developer.mozilla.org/en-US/docs/Web/Security/Secure_Contexts)). Real pushes still go through the browser vendor's push service. There is no offline simulator, so automated tests would stub `sendNotification`.

---

## 4. Baseline: in-app inbox in Cadence's own SQLite

Cadence could own the whole channel:

- a Drizzle `notifications` table (recipient user, type Comment or Reply, link to lesson or comment, `readAt`, `createdAt`), written in the same transaction as the Comment or Reply
- a loader that reads unread counts and the list
- an action that marks Notifications read

This needs no vendor, no DNS, no keys, no webhooks and no cost, and it fits single-process plus one SQLite file directly. Tests can run against the real database. The limits are that updates only appear on page load or revalidation (live updates would need polling or SSE), and that Notifications don't reach users who are off the site. This row is also the natural source of truth if email or push is added later. (These are design observations, not vendor claims.)

---

## Comparison

| Option | Channel | Free tier / small-volume cost (as of 2026-11-29) | Node SDK | Single-process fit | Setup | Local testing |
|---|---|---|---|---|---|---|
| Postmark | Email | 100/mo free (no overage); Basic $15/mo for 10k, $1.80 per 1k extra | `postmark` 5.1.1, TS, MIT | One API call per send; webhooks optional | Account approval; Sender Signature or domain DKIM + Return-Path CNAME | `POSTMARK_API_TEST` token; blackhole and bounce-testing addresses; Sandbox Servers (count toward volume) |
| Resend | Email | 3,000/mo free, 100/day cap; Pro $20/mo for 50k | `resend` 6.41.0, TS, MIT | One API call; webhooks optional | Verified domain required: DKIM TXT, SPF TXT+MX (or CNAME) on `send.` | `delivered@`, `bounced@`, `complained@resend.dev` (count toward quota) |
| Amazon SES | Email | $0.10 per 1k; up to $200 new-account credits | `@aws-sdk/client-sesv2` 3.x, TS; or SMTP/nodemailer | One API call; needs IAM creds; events via SNS (optional) | Sandbox per Region (verified recipients only, 200/day) until production access; Easy DKIM; custom MAIL FROM for SPF alignment | Mailbox simulator (`success@`, `bounce@` and others; not counted toward quota, but billed); Mailpit over SMTP |
| Knock | In-app (+ email/push via providers) | 10,000 messages/mo free; Starter $250/mo | `@knocklabs/node` 1.41.1; `@knocklabs/react` 0.15.1 | Server: outbound calls only. Client: vendor websocket; RS256 user token; user sync | Dashboard; signing key; email provider DNS if used | Dev environment; sandbox mode (no provider delivery) |
| Novu (Cloud) | In-app (+ email/push via providers) | 10,000 workflow runs/mo free; Pro from $30/mo | `@novu/api` 3.21.0 (beta); `@novu/react` 3.21.0 | Server: outbound triggers (Bridge needs public route). Client: real-time Inbox; HMAC hash. Self-host needs Mongo + Redis + workers | Dashboard; HMAC; email provider DNS if used | Dev environment; `npx novu dev` tunnel |
| MagicBell | In-app (+ web push, email) | 1,000 deliveries/mo free; Startup $249/mo | `magicbell-js` 2.0.1; `@magicbell/react` 1.14.0 | Server: outbound calls; client components; user JWT | Dashboard; JWT signing; details unverified (docs 404) | Not verified (docs pages 404) |
| Web Push (`web-push`) | Browser push | Free (browser push services) | `web-push` 4.0.0 (ESM, no bundled types) | Service worker + subscriptions table + send loop; no worker needed | HTTPS, VAPID keys, manifest; iOS needs Home Screen install (16.4+) | Works on `http://localhost`; real push service still used; stub in tests |
| Own SQLite inbox | In-app | Free | none (Drizzle) | Native fit | None | Real DB in tests |

## Trade-offs that matter for the channel decision (#6)

1. **Reach when the user is away.** Email reaches everyone with an address. Web push reaches only users who opted in on a supporting browser, and on iPhone only Home Screen installs. In-app (hosted or own SQLite) reaches users only when they come back to Cadence.
2. **Operational setup versus code inside Cadence.** Email needs DNS (DKIM, SPF/Return-Path, DMARC alignment) and, for Postmark and SES, an account review or sandbox exit, but very little code. Web push needs no DNS but the most app code (service worker, subscription storage, expiry handling). Hosted inboxes move the code to a vendor, but add user sync, token signing and a client socket.
3. **Fit with single-process plus SQLite and no queue.** Every option can send inline from the request with an HTTPS call. None strictly needs a worker. Without a queue, retries and failure handling are Cadence's job (or the vendor's, for Knock, Novu and MagicBell). Self-hosted Novu would break the no-Redis, no-worker constraint.
4. **Where the source of truth lives.** With a hosted inbox, Notifications and their read state live in a vendor's database, separate from Cadence's SQLite. With the own-table baseline, they stay local and can feed email or push later.
5. **Cost at the expected volume.** Hundreds to low thousands per month fits the free tiers of Resend (watch the 100/day cap), Knock and Novu. It may exceed MagicBell's 1,000 deliveries and Postmark's 100/month free tier. SES costs cents. Knock counts each channel delivery separately, so in-app plus email doubles usage.
6. **Testing without real sends.** Postmark (test token, blackhole), Resend (`resend.dev` addresses), SES (mailbox simulator) and Knock (sandbox mode) all have documented no-delivery paths, but several still count toward quota or billing. SMTP-based sending can use Mailpit fully offline. Web push has no simulator. The own-table baseline is fully testable in-process.
7. **SDK maturity and lock-in.** The email SDKs are stable and typed. `@knocklabs/react` is pre-1.0, `@novu/api` is labelled beta (with `@novu/node` deprecated), `web-push` v4 has no matching types package, and which MagicBell packages are current is unclear. Hosted inboxes also bring vendor-specific UI components.
8. **Security surface.** Hosted feeds must be locked down with signed tokens (Knock: open by default; Novu: HMAC). Push endpoints must be kept secret and subscribe calls protected from CSRF. Email webhooks, if used, need signature checks on a public route.
