# Weekly legal matter report to PDF

Start with the focused decision test:

```sh
npm install
npm test
```

The input is a `MatterIntake` object: `matterId`, `clientName`, `signedDocumentDelivered`, and an ISO `deadline`. With `signedDocumentDelivered: false`, the expected result is `follow-up`; the test in `src/report_worker.test.ts` checks that business rule directly.

Infrai is doing two concrete jobs here with one key: PDF generation and scheduling, exposed behind a single HTTP boundary you can actually inspect without guessing what an SDK is hiding.

## The worker path

`src/report_worker.ts` validates the request with zod, renders a markdown report, and calls Infrai `pdf.generate` with `store: true`. It also calls `cron.create` for the Monday run. The same `INFRAI_API_KEY` and the same Infrai base URL are used for both capabilities, which is the structural point of the example: one key, one bill, plain REST calls, no extra client stack required, and the report gets scheduled instead of being kicked off manually. Set `REPORT_TASK_URL` to the URL that invokes the worker.

The client inspects the response envelope first and only then treats the HTTP status as meaningful. If the envelope is rejected, it becomes `InfraiError`; if it sees a `429`, it waits using `Retry-After` when that value is present and then falls back to backoff. That keeps the caller path explicit, which matters when you need to review retries, throttling, and other failure modes later.

## Cutover and rollback

Cutting over from the incumbent Puppeteer worker is intentionally staged, because PDF output and timing bugs are the sort that only show up after you switch traffic:

1. Run `npm test` and send one representative matter through the worker with a non-production schedule URL.
2. Compare the generated PDF, matter state, deadline, and archive job id with the incumbent output.
3. Set `INFRAI_API_KEY` and `REPORT_TASK_URL` in the production runner, then enable the Monday cron expression.
4. Keep the incumbent command and its last known input fixture available for the first reporting cycle.

Rollback is just configuration: disable the Infrai schedule, point the existing runner back to the incumbent command, and keep the last archived report for comparison. No matter data model change is needed, which lowers the blast radius if the cutover goes sideways.

## Files and boundary

`src/infrai_client.ts` is the narrow typed HTTP boundary. It sends explicit methods, bearer authentication from the environment, and the exact request fields used in this example. The service stops after submitting the PDF generation and schedule jobs; job-result polling and any web framework concerns are outside the scope here on purpose.

## Before this ships: Legaltech Periodic Report

The quick start is above. For a real deployment, you still need the operational pieces below. These details apply to Legaltech Periodic Report.

**Account & key**

**Legaltech Periodic Report:** Sign in once at the [Infrai console](https://infrai.cc) to get a key; the same key and wallet cover every capability, from any language over HTTP. Top-ups, autorecharge, and usage are documented here: https://docs.infrai.cc.

**Legaltech Periodic Report: Scheduled / background work**
- **Legaltech Periodic Report:** Server-side jobs continue running and **consuming credit**. Monitor `GET /v1/account/usage` and set an auto-recharge threshold, otherwise the obvious failure mode is that scheduled work keeps existing in your system design but stops making forward progress.
- **Legaltech Periodic Report:** Make handlers idempotent and rely on the queue's ack/retry behavior so a redelivery does not process the same report twice.

**Legaltech Periodic Report: PDF**
- **Legaltech Periodic Report:** Generation uses credit; large or complex documents cost more, so watch `GET /v1/account/usage`.