# ChronoMesh project guide

ChronoMesh is a webhook-delivery application with a React monitoring dashboard and a Node.js/Express backend. It records outgoing events in MongoDB, uses MongoDB Change Streams and a reconciliation loop to put delivery jobs on BullMQ, and uses Redis (Memurai is suitable for local development) to coordinate delivery workers.

This guide describes the implementation in this repository. Items labelled **Proposed** are recommendations, not features to assume are already available.

## Contents

- [What the project does](#what-the-project-does)
- [Architecture and delivery lifecycle](#architecture-and-delivery-lifecycle)
- [Current capabilities](#current-capabilities)
- [API overview](#api-overview)
- [Run locally](#run-locally)
- [Configuration](#configuration)
- [Advantages and trade-offs](#advantages-and-trade-offs)
- [Proposed next steps](#proposed-next-steps)
- [Known limitations and operational notes](#known-limitations-and-operational-notes)

## What the project does

ChronoMesh accepts an event and an active webhook endpoint, stores the event as an outbox record, assigns it to a configured region, and asynchronously delivers it to the endpoint. The dashboard provides pages for the overview, webhook endpoints, event creation/history, failed deliveries, and monitoring.

The backend is an ES-module Node.js application built with Express, Mongoose, BullMQ, and ioredis. The frontend is a React application built and served in development by Vite.

## Architecture and delivery lifecycle

1. A client creates a webhook endpoint and then submits an event referring to that webhook.
2. The backend validates the request and stores a `PENDING` `OutboxEvent` document in MongoDB, including a generated event ID and region assignment.
3. A MongoDB Change Stream watches for inserted outbox records. The watcher adds an event-specific job to the `webhook-delivery` BullMQ queue when the event belongs to its region.
4. A reconciliation service runs at startup and every 30 seconds. It repairs stale processing leases, assigns old unassigned events, and re-enqueues pending events that are missing queue jobs.
5. A worker claims a time-limited lease, writes a `DeliveryAttempt`, loads the endpoint's signing secret, and sends an HTTP POST request. The worker runs with concurrency 10 and uses a five-second request timeout.
6. Requests include a JSON event body and the `X-ChronoMesh-Signature`, `X-ChronoMesh-Event-Id`, and `Idempotency-Key` headers. The signature is HMAC-SHA256 over the serialized request body.
7. A 2xx response marks the event `DELIVERED`. Retryable failures use BullMQ's exponential backoff (initial delay 1 second, up to five job attempts); permanent failures can stop earlier. Exhausted jobs are marked `FAILED`.
8. Region and worker heartbeat/monitoring services report current health. The region failover scheduler can reassign eligible pending or expired-lease events from an unhealthy configured region to a healthy one.

### Main code areas

| Area | Responsibility |
| --- | --- |
| [backend/server.js](../backend/server.js) | Express setup, route mounting, startup and background service lifecycle |
| [backend/controllers/](../backend/controllers/) and [backend/routes/](../backend/routes/) | HTTP handlers and API route definitions |
| [backend/models/](../backend/models/) | MongoDB/Mongoose records for outbox events, webhooks, attempts, region health, and worker status |
| [backend/queues/webhookQueue.js](../backend/queues/webhookQueue.js) and [backend/workers/webhookWorker.js](../backend/workers/webhookWorker.js) | BullMQ configuration and webhook delivery |
| [backend/services/outboxWatcher.js](../backend/services/outboxWatcher.js) and [backend/services/outboxReconciler.js](../backend/services/outboxReconciler.js) | Change Stream enqueueing and recovery/reconciliation |
| [backend/services/](../backend/services/) | Region registry, assignment, heartbeats, failover, signing, and other services |
| [backend/services/signatureService.js](../backend/services/signatureService.js) | HMAC signature creation and verification |
| [frontend/src/pages/](../frontend/src/pages/) | Dashboard, endpoints, events, failed deliveries, and monitoring screens |
| [frontend/src/api.js](../frontend/src/api.js) | Frontend API base URL and Axios configuration |

## Current capabilities

- Register and list webhook endpoints. A random signing secret is generated at registration and returned once; endpoint listing omits the secret.
- Create events, list up to the latest 100 events, and retrieve an event by ID.
- Persist event status and delivery-attempt history.
- Retry transient delivery errors with exponential backoff.
- Coordinate workers with event leases and avoid duplicate queue jobs using event IDs.
- Send signed webhook requests and include a receiver-facing idempotency key.
- Run a built-in receiver at `POST /api/test-receiver`. It verifies the signature and records an idempotency receipt, making it useful for local demonstrations.
- Expose queue, worker, and region monitoring APIs and dashboard views.
- Configure local and peer regions using environment variables; heartbeat health and failover logic are present in the backend.

The built-in receiver is a demonstration receiver that persists a receipt. It is not a general-purpose business consumer.

### Sample testing URL

For a successful local delivery test, register this URL as a webhook endpoint:

```text
http://localhost:5000/api/test-receiver
```

Then create an event and select that endpoint. The built-in receiver verifies the request signature, records the event receipt, and returns a successful response. Start the backend before testing. This URL is for local development; it is not a public endpoint.

The current backend does not provide a built-in failure-test URL such as `/api/test-failure`. To test retries, configure a separate test receiver that intentionally returns an HTTP error.

## API overview

All API paths are mounted under `/api`.

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Basic service health response |
| `POST` | `/events` | Create an event |
| `GET` | `/events` | List the latest events (payload is omitted) |
| `GET` | `/events/:eventId` | Get event details |
| `POST` | `/webhooks` | Register a webhook endpoint |
| `GET` | `/webhooks` | List endpoints without their signing secrets |
| `GET` | `/deliveries/:eventId` | Get delivery attempts for an event |
| `GET` | `/regions` | Read region health |
| `POST` | `/regions/heartbeat` | Accept an authenticated configured-peer heartbeat |
| `GET` | `/monitoring/overview` | Read queue and region metrics |
| `GET` | `/monitoring/workers` | Read recent worker heartbeats |
| `POST` | `/test-receiver` | Built-in signed, idempotent demonstration receiver |

Example event request:

```json
{
  "eventType": "payment.completed",
  "webhookId": "ID_RETURNED_WHEN_REGISTERING_THE_WEBHOOK",
  "payload": {
    "transactionId": "TXN-1001",
    "amount": 2500,
    "currency": "INR"
  }
}
```

Event creation returns `201` with the generated `eventId`, status, and assigned `regionId`. Event types must be non-empty strings of at most 150 characters; payloads must be JSON objects, and the referenced webhook must be active.

## Run locally

### Prerequisites

- Node.js and npm.
- MongoDB configured as a **replica set** or a sharded cluster. A standalone MongoDB server is insufficient because ChronoMesh uses Change Streams.
- Redis, or a Redis-compatible service such as Memurai, available to the backend.

### 1. Configure the backend

In PowerShell, create `backend\.env` (do not commit it) with your local connection settings:

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/chronomesh?replicaSet=rs0
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
PORT=5000
FRONTEND_URL=http://localhost:5173
REGION_ID=local-region
REGION_NAME=Local Development
PUBLIC_BASE_URL=http://localhost:5000
```

The MongoDB URI is an example for a locally configured replica set named `rs0`. Change it to match your MongoDB setup. Start MongoDB and Redis/Memurai before starting the backend.

Install dependencies and start the backend in one terminal:

```powershell
cd C:\Users\s\Desktop\ChronoMesh\backend
npm ci
npm run dev
```

For a non-watch run, use `npm start` instead. On startup, the backend connects to MongoDB, checks that Change Streams are supported, and pings Redis before listening on port 5000 (or the configured `PORT`).

Check the service from another terminal:

```powershell
Invoke-RestMethod http://localhost:5000/api/health
```

This endpoint confirms the HTTP service is responding; it is not a detailed dependency or queue diagnostic.

### 2. Start the frontend

In a second terminal:

```powershell
cd C:\Users\s\Desktop\ChronoMesh\frontend
npm ci
npm run dev
```

Open the Vite URL printed in the terminal (normally `http://localhost:5173`). The frontend defaults to `http://localhost:5000/api`. To change it, set `VITE_API_URL` in a frontend environment file, for example:

```dotenv
VITE_API_URL=http://localhost:5000/api
```

The backend's `FRONTEND_URL` must match the browser origin so the configured CORS policy allows dashboard requests.

### 3. Try a local delivery

Register the built-in receiver as an endpoint. Run from PowerShell:

```powershell
$webhook = Invoke-RestMethod -Method Post `
  -Uri http://localhost:5000/api/webhooks `
  -ContentType 'application/json' `
  -Body (@{
    name = 'Local ChronoMesh receiver'
    url = 'http://localhost:5000/api/test-receiver'
  } | ConvertTo-Json)

$webhook
```

Save the returned `webhook.secret` securely if you need to verify signatures in another receiver. It is returned only at registration and is not included in later endpoint listings.

Create an event using the returned webhook ID:

```powershell
$event = Invoke-RestMethod -Method Post `
  -Uri http://localhost:5000/api/events `
  -ContentType 'application/json' `
  -Body (@{
    eventType = 'payment.completed'
    webhookId = $webhook.webhook._id
    payload = @{
      transactionId = 'TXN-1001'
      amount = 2500
      currency = 'INR'
    }
  } | ConvertTo-Json -Depth 10)

$event
```

Follow delivery using the event ID:

```powershell
Invoke-RestMethod "http://localhost:5000/api/events/$($event.event.eventId)"
Invoke-RestMethod "http://localhost:5000/api/deliveries/$($event.event.eventId)"
```

The event should eventually report `DELIVERED`; the delivery-attempt record should report a successful HTTP response. The dashboard's Events and Monitoring pages can also be used to observe activity.

### Frontend checks

From `frontend\`, the available project scripts are:

```powershell
npm run build
npm run lint
```

The backend package currently has no configured automated test suite: its `npm test` script intentionally exits with “no test specified”.

## Configuration

Set backend variables in `backend\.env`. Never put production credentials or signing secrets in source control.

| Variable | Purpose | Default / requirement |
| --- | --- | --- |
| `MONGODB_URI` | MongoDB connection string | Required; database must support Change Streams |
| `REDIS_HOST` | Redis-compatible host | `127.0.0.1` |
| `REDIS_PORT` | Redis-compatible port | `6379` |
| `REDIS_PASSWORD` | Redis password, if configured | Optional |
| `PORT` | Backend HTTP port | `5000` |
| `FRONTEND_URL` | Allowed browser origin for CORS | `http://localhost:5173` |
| `REGION_ID` | This instance's region ID | `local-region` |
| `REGION_NAME` | Display name of this region | `Local Development` |
| `PUBLIC_BASE_URL` | Base URL advertised for this region | `http://localhost:5000` |
| `REGION_PEERS` | Comma-separated peer entries in `region-id=https://host` form | Empty; no remote peers |
| `REGION_SHARED_TOKEN` | Shared token used for peer heartbeat authentication | Needed for authenticated peer heartbeats |
| `WORKER_ID` | Optional worker identity override | Generated/derived by worker service |
| `NODE_ENV` | Runtime environment | `development` when not set |
| `REGION_PRIMARY` | Region primary flag stored in region configuration | Defaults to `false`; verify its intended use before relying on it |

For production, configure HTTPS peer URLs, a strong shared token, secure MongoDB/Redis credentials, and appropriate network access. The development receiver permits local HTTP URLs only outside production; endpoint URL validation is implemented in the backend.

Frontend variable:

| Variable | Purpose | Default |
| --- | --- | --- |
| `VITE_API_URL` | API base URL including `/api` | `http://localhost:5000/api` |

## Advantages and trade-offs

| Design choice | Advantages | Trade-offs |
| --- | --- | --- |
| MongoDB outbox records | Events and delivery state are durable and inspectable; the event is persisted before asynchronous delivery begins | MongoDB must be operated and backed up; Change Streams require a replica set or sharded cluster |
| BullMQ + Redis-compatible queue | Keeps HTTP event creation separate from slow receiver calls; provides retries and worker concurrency | Adds another stateful service; queue availability and MongoDB state must be monitored together |
| Reconciliation and leases | Helps recover pending events when a stream notification or worker is interrupted; reduces concurrent processing of the same event | More background behavior and operational complexity; lease/retry paths need integration testing |
| Region assignment and health heartbeats | Provides a foundation for distributing work and moving eligible events away from unhealthy regions | Requires correctly configured, reachable peers and careful shared-state/queue topology; a single local region does not demonstrate real multi-region resilience |
| HMAC signatures and idempotency headers | Receivers can authenticate messages and deduplicate repeats | Receiver code must verify signatures and make its own side effects idempotent; this does not create exactly-once delivery |
| React dashboard | Offers a visual way to inspect endpoints, events, failures, and monitoring | The dashboard depends on the backend and currently does not replace operational alerting or production access controls |

Delivery is **at least once**, not exactly once. A receiver may process a request and lose its response; ChronoMesh can retry that event. Receivers should store and enforce idempotency keys before applying non-repeatable business effects.

## Proposed next steps

These are suggestions for a production-ready roadmap; they are not claims about current repository functionality.

1. **Add backend tests.** Cover event validation, signing and verification, retry classification, lease recovery, duplicate receiver requests, and region reassignment. Add integration tests using disposable MongoDB replica-set and Redis-compatible services.
2. **Secure administrative APIs.** Add authentication and role-based authorization for endpoint management, event inspection, and retries before exposing the API or dashboard beyond a trusted network.
3. **Formalize deployment topology.** Document and test whether regional workers share MongoDB and Redis or use region-local services, how region heartbeats are routed, and how failover handles queue state across that topology.
4. **Improve operability.** Add structured logs, metrics and alerting for queue age/depth, retry exhaustion, stale leases, receiver latency, and region heartbeat loss. Provide a readiness endpoint that checks dependencies separately from basic liveness.
5. **Add lifecycle controls.** Define retention/archival for events and attempts, payload size limits and privacy controls, and pagination/filtering for history APIs.
6. **Expand delivery controls.** Consider configurable retry policy, receiver timeouts, dead-letter/replay workflows, and documented operator procedures for failed events.
7. **Add environment templates and deployment guidance.** Provide a sanitized `.env.example`, supported runtime versions, container/CI setup, backup/restore steps, and production HTTPS/TLS configuration.

## Known limitations and operational notes

- MongoDB must be configured for Change Streams. A standalone local MongoDB instance will fail backend startup.
- MongoDB and Redis/Memurai are required for normal backend startup; start both dependencies before `npm run dev`.
- The implemented local demonstration route is `POST /api/test-receiver`. There is **no** `/api/test-failure` route mounted in the current [backend/server.js](../backend/server.js); use a separately controlled test receiver that returns an error if you need to demonstrate retry behavior.
- The delivery retry endpoint is not currently mounted in `backend/routes/deliveryRoutes.js`, even though a retry handler exists in the delivery controller. Do not rely on a manual retry API until it is wired and tested.
- Region code is present, but meaningful failover requires multiple correctly configured, reachable region instances and an explicitly validated data/queue topology. Running one local region only verifies local assignment.
- Keep webhook signing secrets, database credentials, Redis credentials, and region shared tokens private. The create-webhook response displays its signing secret once.
- The repository does not currently define a backend test suite. Treat production readiness and resilience claims as requiring additional deployment and failure testing.
