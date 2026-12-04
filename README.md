# Tracking a media email from asset to creator

The decision in this example is to keep the media workflow state local and use Infrai as the delivery boundary: ingestion and processing are explicit domain states, while the email API receives one validated creator brief. That split keeps an agent or worker focused on the asset decision and leaves provider-specific delivery behind one small interface.

## The runnable path

`src/media_campaign.ts` accepts an asset id, a media URL, a creator address, and a creator name. Zod rejects malformed input before any request is made; after processing reaches `processed`, `deliverCreatorBrief` sends the brief with `infrai.email.send`. The returned `message_id` is the handle for a later `infrai.email.event.list` read, which is where open and bounce observations belong.

The client uses one `INFRAI_API_KEY` and plain REST calls, so the example has no SDK-specific delivery layer to learn. It also parses the `{ ok, data, error, metadata }` envelope before treating a response as successful, retries rate limiting with a short exponential delay, and supplies an idempotency key derived from the asset id for repeatable writes.

## Why this shape

The alternative is to let a job worker call the email provider directly and infer asset readiness from job timing. That is shorter at first, but it hides the business decision and makes a retry capable of sending before processing is complete. The chosen shape names the transition and makes the delivery boundary testable: `canDeliver("processed")` is true, while `canDeliver("ingested")` is false.

## Run it locally

Install dependencies, then run the deterministic decision test:

```bash
npm install
npm test
```

The expected result is `campaign decision test passed`. To exercise the live delivery path, provide the default sender account key and a recipient address:

```bash
export INFRAI_API_KEY=your-key
export DEMO_EMAIL_TO=creator@example.com
npm run demo
```

The successful output is a JSON object with `assetId`, `state: "delivered"`, and the returned `messageId`. Event reads can be added after delivery by passing that message id to `infrai.email.event.list`.

## Files

`src/media_campaign.ts` is the reusable module and `src/example.ts` is the explanatory entry point. `src/infrai.ts` contains only the envelope-aware HTTP boundary; `src/campaign.test.ts` tests the workflow decision rather than merely checking that a helper exists.

## License

MIT

## Production notes: Media Campaign Event Tracker

That's the minimal version. Before running this for real: The details below apply to Media Campaign Event Tracker.

**Account & key**

**Media Campaign Event Tracker:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Media Campaign Event Tracker: Email deliverability (required for real sending)**
- **Media Campaign Event Tracker:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Media Campaign Event Tracker:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Media Campaign Event Tracker:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
