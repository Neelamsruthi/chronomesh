ChronoMesh -- 
This guide explains how to manually demonstrate ChronoMesh from the
React dashboard: which webhook URL to select, what JSON payload to
enter, how to test successful delivery, how to trigger HTTP 500 retries,
and how to verify the results in MongoDB Compass.
1. Start the application
Ensure MongoDB is running as a replica set and Memurai (or another
Redis-compatible service) is running.

Backend terminal:
cd C:\Users\s\Desktop\ChronoMesh\backend
node server.js
Frontend terminal:
cd C:\Users\s\Desktop\ChronoMesh\frontend
npm run dev
Open http://localhost:5173.

Optional backend health check:
curl http://localhost:5000/api/health
2. Which webhook URL should you select?
Use these two local endpoints for the demonstration:
  Purpose           Webhook name           URL                                         Expected result
  Successful        chronomesh           http://localhost:5000/api/test-receiver   HTTP 200
delivery                                                                             
Intentional       Retry Test Webhook   http://localhost:5000/api/test-failure    HTTP 500
failure / retry
test
Do not select the unrelated external payment URL for these local
tests.

If either local webhook is not registered, open Endpoints in the
frontend and register it. Do not create duplicates if the endpoint is
already listed and active.

The backend generates a unique signing secret during registration. Save
it securely when shown. Never publish it or commit it to source control.
3. Test A -- Successful delivery
Open http://localhost:5173/events.

In the Create New Event form, enter:

Event Type
payment.completed
Select Webhook Endpoint
chronomesh — http://localhost:5000/api/test-receiver
Event Payload (JSON)
{
  "transactionId": "TXN-1001",
  "customer": "John",
  "amount": 2500,
  "currency": "INR",
  "status": "SUCCESS"
}
Click Create Event.
What happens?
1. React sends the event to POST /api/events.
2. Express validates the event type, payload and webhook ID.
3. The backend creates an OutboxEvent in MongoDB and assigns a
   region.
4. MongoDB Change Streams detect the new outbox document.
5. The outbox watcher adds a job to BullMQ.
6. The worker claims the event lease, loads the webhook and signs the
   serialized payload with HMAC-SHA256.
7. The worker sends an HTTP POST request to /api/test-receiver.
8. The receiver verifies the signature and checks the idempotency key.
9. The receiver records a completed receipt and returns HTTP 200.
10. The worker records a successful delivery attempt and marks the event
    DELIVERED.
Verify success
In the backend terminal, look for a delivery log similar to:
Webhook delivered: <eventId>
Delivery job completed: <eventId>
In MongoDB Compass, open database chronomesh, collection
outboxevents, and find the event by its eventId.

Expected values:
- eventType: payment.completed
- status: DELIVERED
- attempts: normally 1 for the first successful attempt
- regionId: the configured region, for example local-region
- deliveredAt: populated
Then inspect deliveryattempts. The matching record should have
status: SUCCESS, httpStatus: 200, and attemptNumber: 1.

Inspect processedwebhooks. The receiver receipt should have the
matching eventId and idempotencyKey, status: COMPLETED, and a
saved responseBody.
4. Test B -- Intentional HTTP 500 and retries
This test requires the development-only /api/test-failure route to be
present in backend/server.js and the backend to have been restarted.

The route should only be enabled outside production:
if (process.env.NODE_ENV !== "production") {
  app.post("/api/test-failure", (req, res) => {
    console.log("TEST FAILURE ENDPOINT: Returning HTTP 500");

    return res.status(500).json({
      success: false,
      message: "Intentional failure for retry testing",
    });
  });
}
Check the endpoint:
curl -X POST http://localhost:5000/api/test-failure -H "Content-Type: application/json" -d "{}"
It should return HTTP 500 with:
{
  "success": false,
  "message": "Intentional failure for retry testing"
}
Create the failing event
In the Events page, enter:

Event Type
order.failed.test
Select Webhook Endpoint
Retry Test Webhook — http://localhost:5000/api/test-failure
Event Payload (JSON)
{
  "orderId": "ORD-2001",
  "customer": "David",
  "amount": 4500,
  "status": "PAYMENT_PENDING"
}
Click Create Event.
Retry configuration
The current queue configuration is:
defaultJobOptions: {
  attempts: 5,
  backoff: {
    type: "exponential",
    delay: 1000,
  },
  removeOnComplete: 1000,
  removeOnFail: false,
}
For a retryable HTTP 500 response, the approximate schedule is:

  Attempt     Approximate delay before attempt
  1                                  Immediate
2                                   1 second
3                                  2 seconds
4                                  4 seconds
5                                  8 seconds

Actual elapsed time can be longer due to request processing and queue
scheduling. The worker classifies some errors as unrecoverable, so not
every error receives all five attempts.
Verify retries
Watch the backend terminal for repeated failed-delivery logs.

In MongoDB Compass, inspect deliveryattempts and filter by the failing
event's eventId.

After all five retryable attempts are exhausted, the expected result is:
- Five DeliveryAttempt records for the event.
- Each attempt has status: FAILED.
- The records contain the HTTP status and error information.
- The outbox event eventually has status: FAILED.
- The outbox event has attempts: 5.
- lastError describes the delivery failure.
Do not mark this test as passed until the attempt records and final
event status have been checked.
5. Test C -- Duplicate delivery / idempotency
The built-in receiver uses the event ID as the idempotency key. If an
already-completed event is received again, it returns the saved response
with duplicate: true.

A script is available at:
backend/scripts/testDuplicateDelivery.js
Run it from the backend directory while the backend server is running:
node scripts/testDuplicateDelivery.js
Make sure the event ID in the script belongs to an event previously
delivered to /api/test-receiver. Update the ID if necessary.

Expected output includes:
HTTP Status: 200
duplicate: true
SUCCESS: Duplicate event detected!
Verify the matching document in processedwebhooks: status should be
COMPLETED and idempotencyKey should match the event ID.

This script sends a repeated request directly to the receiver. It does
not enqueue another BullMQ job or increment the original outbox event's
delivery attempts.
6. What to inspect in MongoDB Compass
Open the chronomesh database.
outboxevents
Inspect eventId, eventType, status, attempts, regionId,
webhook, deliveredAt, and lastError.
deliveryattempts
Inspect eventId, attemptNumber, status, httpStatus,
responseBody, error, startedAt, completedAt, and durationMs.
processedwebhooks
Inspect idempotencyKey, eventId, status, responseBody, and
processedAt.
webhooks
Inspect name, url, active, and createdAt. Do not expose signing
secrets.
7. Presentation order
For a live demonstration:
1. Open the dashboard and introduce ChronoMesh.
2. Show the two local webhook endpoints on the Endpoints page.
3. Create payment.completed using /api/test-receiver.
4. Show the outbox event in MongoDB Compass.
5. Show successful delivery in the backend terminal and
   deliveryattempts.
6. Run the duplicate-delivery script and show duplicate: true.
7. Create order.failed.test using /api/test-failure.
8. Show the repeated HTTP 500 failures and inspect the attempt records.
9. Show the final failed event in outboxevents.
10. Open Monitoring and explain the worker and region health information
    available in the current deployment.
8. Manual test checklist
- [ ] MongoDB replica set is running.
- [ ] Memurai is running.
- [ ] Backend starts successfully.
- [ ] Frontend starts successfully.
- [ ] /api/health returns a healthy response.
- [ ] Successful test webhook is registered and active.
- [ ] Failure test webhook is registered and active.
- [ ] payment.completed is created using /api/test-receiver.
- [ ] Successful event becomes DELIVERED.
- [ ] Successful DeliveryAttempt record is visible.
- [ ] Receiver idempotency receipt is COMPLETED.
- [ ] Duplicate-delivery script returns duplicate: true.
- [ ] order.failed.test is created using /api/test-failure.
- [ ] HTTP 500 causes retry attempts.
- [ ] Expected attempt records are visible.
- [ ] Event becomes FAILED after retryable attempts are exhausted.
- [ ] Monitoring page is checked.
9. Important notes
- Use http://localhost:5000/api/test-receiver for successful local
  delivery tests.
- Use http://localhost:5000/api/test-failure for intentional HTTP
  500 retry tests.
- The failure route is for development testing only. Remove it or keep
  it disabled in production.
- Do not use the unrelated external payment URL for these local
  tests.
- The queue is configured for up to five attempts, but unrecoverable
  errors may stop earlier.
- ChronoMesh provides at-least-once delivery with receiver-side
  idempotency; do not claim exactly-once delivery to arbitrary
  external systems.
- A single local region test demonstrates local assignment, not live
  multi-region failover.