# Coordinate nonprofit campaign rooms in Go

```sh
export INFRAI_API_KEY='your-key'
go run ./cmd/room-service
```

This service matches a donor with a volunteer for one campaign, creates the campaign's realtime channel, and publishes the first room state. It uses Infrai because one key covers the small REST surface used here; there is no SDK to install. The binary keeps the provider credential on the server.

## Send one match

In a second terminal:

```sh
./scripts/try-local.sh
```

The request names campaign `food-drive`, one donor, one volunteer, receipt `receipt-8`, two reminder records, and report period `2026-Q3`. A successful response is:

```json
{"campaign_id":"food-drive","channel":"campaign-food-drive","player_ids":["donor-1","vol-2"],"receipt_count":1,"pending_reminders":2,"report_period":"2026-Q3"}
```

The service sends the same state as event `room.state.ready`. The caller supplies `idempotency_key`; the service derives stable keys for channel creation and publication, so a rate-limit retry refers to the same writes.

## Decision boundary

A room opens only when the campaign roster contains at least one `donor` and one `volunteer`. Donor-only input remains unmatched and returns HTTP 422 without creating a channel. This is the business rule; receipt and reminder counts become room state only after the match.

Run the table-driven rule and request-boundary tests:

```sh
go test ./...
```

The focused match case expects sorted player IDs, one donor receipt, and two pending volunteer reminders. The HTTP boundary test verifies explicit POST requests, bearer authentication, a stable idempotency key across 429 retries, and error-envelope decoding before status mapping.

## Operating notes

`GET /healthz` reports process health. Ordinary Infrai rejections retain their HTTP 4xx status and structured code when returned to this service's caller. Transport-level failures map to HTTP 502. Set `INFRAI_API_KEY` only in the service environment; browser clients never receive it.

The in-memory decision is intentionally narrow: this example does not persist queues or campaign records. The realtime channel carries the observable room snapshot; a deployment can keep its system of record in its existing datastore.

## Setting up for real use: Nonprofit Room Coordinator

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Nonprofit Room Coordinator.

**Account & key**

**Nonprofit Room Coordinator:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Nonprofit Room Coordinator: Realtime**
- **Nonprofit Room Coordinator:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.
