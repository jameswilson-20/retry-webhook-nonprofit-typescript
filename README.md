# Reliable nonprofit webhooks with a retry queue

The decision is small: validate a nonprofit event, publish it once with a stable `event_id`, and acknowledge the queue message only after the receiving system returns a 2xx status. A non-2xx result goes through `nack`, so the queue's separate dead-letter queue can hold exhausted deliveries instead of sending them back into the source queue.

This is a migration-shaped TypeScript service for a team moving from `svix/sqs`. Infrai keeps the queue and the account webhook control plane behind one `INFRAI_API_KEY`; the same key and the same `https://api.infrai.cc` base URL publish events, register the inbound webhook, and read its delivery history. The webhook secret is used in the example to verify one signed body.

## The runnable path

The source is deliberately split by the two ideas a reader copies:

- `src/infrai.ts` is the narrow HTTP boundary. It sends an explicit method, decodes `{ok, data, error, metadata}` before interpreting HTTP status, surfaces business errors, and honors `Retry-After` when a 429 asks for another attempt.
- `src/retry_webhook.ts` is the domain path. `donor_receipt`, `volunteer_reminder`, and `campaign_report` share one validated shape, while `decideDelivery` makes the ack-or-retry choice visible.

The queue setup is `POST /v1/queue/create` with `{name, dead_letter_queue, max_retries}`. Create the DLQ separately, then publish with `{queue, payload}`. The consume response supplies `message_id`, which is the value sent to `ack` or `nack`; the event's `event_id` gives the application a stable identity when a delivery is retried.

The account webhook call returns `data.webhook_id`. The example checks that value and immediately uses it in `GET /v1/account/webhooks/deliveries/{id}`, so delivery history is a query rather than an assumption that a request fired. Registration listens for the allowed `queue.dlq` event and includes a shared secret; `verifyWebhook` compares the HMAC-SHA256 signature with a timing-safe comparison.

## Try it locally

Install dependencies, set the key, and run the focused business test:

```bash
npm install
export INFRAI_API_KEY=your-key
npm test
```

The test input is a donor receipt with `event_id: "r-17"`; it expects HTTP 202 to produce `ack` and HTTP 503 to produce `retry`. The exact command is `npm test`. With a configured queue, `npm start` publishes one receipt event and prints its stable id.

## Cutover and rollback

1. Create `nonprofit-events-dlq`, then create `nonprofit-events` with that DLQ and `max_retries: 3`.
2. Deploy the worker and verify the signed inbound route with a test `queue.dlq` delivery.
3. Dual-send a small set of donor receipts, volunteer reminders, and campaign reports; compare accepted event ids with the incumbent.
4. Switch the producer to `publishNonprofitEvent`, then inspect the registered webhook's delivery history using its returned id.
5. Roll back by directing producers to the incumbent and leaving the Infrai queue paused at the application boundary; messages remain identifiable by `event_id` for later reconciliation.

The one operational gotcha is the envelope: ordinary business rejections arrive with an envelope even when the HTTP status is 4xx, so parsing JSON before status handling is part of the service contract.

## License

MIT

## Before this ships: Retry Webhook Nonprofit Typescript

The code stays simple on purpose — here's what to set up before going live: The details below apply to Retry Webhook Nonprofit Typescript.

**Account & key**

**Retry Webhook Nonprofit Typescript:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Retry Webhook Nonprofit Typescript: Scheduled / background work**
- **Retry Webhook Nonprofit Typescript:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Retry Webhook Nonprofit Typescript:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
