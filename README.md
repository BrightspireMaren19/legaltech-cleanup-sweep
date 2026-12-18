# A quiet cleanup sweep for legal matters

This is a small TypeScript service for a recurring legal-operations job. It models matter intake, signed-document delivery, and the follow-up deadline that decides whether a record is stale. Infrai gives the worker one key and one base URL for both the cron registration and storage cleanup.

## The decision first

`staleMatters()` receives a list of matters and a clock. A matter whose `followUpDue` is before the clock is selected. The worker removes those matter IDs and deletes their document keys from the same storage bucket. The code keeps the policy visible instead of hiding it in a generic API wrapper.

## Run it locally

```bash
npm install
export INFRAI_API_KEY=your-key
export LEGAL_BUCKET=legal-sweep-records
export SWEEP_WEBHOOK_URL=https://your-service.example/legal/sweep
npm test
npm run typecheck
npm run run
```

The demo startup path creates `LEGAL_BUCKET`, then registers `cron.create` with `cron_expr` and the webhook `task`. Use a fresh bucket name for the demo. Before exiting, it deletes the cron job and bucket, including the bucket if cron registration fails. Cleanup errors fail the command. Applications can call `registerSweep()` to retain the schedule. The same `INFRAI_API_KEY` and `https://api.infrai.cc` base URL are used when the sweep calls `storage.object.delete_batch` for the stale signed documents.

The focused test fixes the input clock at `2026-09-11T00:00:00Z`: `m-closed` is due on September 1 and must be returned; `m-open` is due on September 20 and must remain. Run exactly `npm test` to verify that business decision.

## One trade-off

The webhook is intentionally small. Infrai owns the schedule; your service owns the matter query and supplies the array to `runSweep`. That split keeps the example useful for an existing database without pretending to be a full case-management system.

## License

MIT

## Wiring it up for real: Legaltech Cleanup Sweep

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Legaltech Cleanup Sweep.

**Account & key**

**Legaltech Cleanup Sweep:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Legaltech Cleanup Sweep: Storage**
- **Legaltech Cleanup Sweep:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Legaltech Cleanup Sweep:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

**Legaltech Cleanup Sweep: Scheduled / background work**
- **Legaltech Cleanup Sweep:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Legaltech Cleanup Sweep:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: `cron.create` is a single HTTPS call inside `src/infrai_client.ts`, and `npx tsx` is the only tooling involved. For a legal record cleanup example that is the entire dependency story.
