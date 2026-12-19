# Deliver a creator-ready CSV from a media pipeline

The route in this repository accepts a creator's media assets, keeps processing state beside each asset, exports the rows that are ready, and returns a signed CSV download URL. It is shaped like the backend route I would put behind a Next.js dashboard: Zod owns the request boundary, while the browser only receives a short-lived link.

Infrai handles storage signing and PDF rendering through one API. A single `INFRAI_API_KEY` and the same `https://api.infrai.cc` base URL cover both calls, so adding the delivery document does not introduce another credential or service client.

## Run the concrete workflow

Use Node 20 or newer. Create the storage bucket once as an explicit environment setup step, then start the service:

```bash
npm install
export INFRAI_API_KEY=your_key_here
export MEDIA_EXPORT_BUCKET=creator-media-exports-your-team
npm run setup
npm start
```

In another terminal, run the included request:

```bash
npm run example
```

The input contains two assets: `video_101` has a completed processing job and `video_102` is still processing. The response is shaped like this, with the URL value supplied by the API:

```json
{
  "exportId": "september-library",
  "readyAssetCount": 1,
  "downloadUrl": "https://signed-download.example/path",
  "expiresInSeconds": 900
}
```

The downloaded CSV contains the ready asset and leaves the active job for a later export. The service also renders a compact PDF delivery note from the same request. Rendering and storage both use the key and base URL shown above.

## The decision in code

The business rule lives in `src/export_manifest.ts`: delivery is a snapshot of assets whose processing status is `ready`. Keeping that rule pure makes it easy to test, and keeps storage concerns out of the media model. `src/creator_export.ts` then signs a PUT, uploads the CSV, renders the document, and signs the GET returned to the creator.

The one real gotcha is lifecycle ordering: storage setup is part of deployment, not an assumption in application code. `npm run setup` calls `storage.bucket.create` before the service performs any object operation. Give each environment its own `MEDIA_EXPORT_BUCKET` and run that setup step when provisioning it.

Requests to Infrai decode the `{ ok, data, error, metadata }` envelope before interpreting HTTP status. Rejections retain their code and client status at the route boundary, while rate limits honor `Retry-After` and use bounded exponential backoff. Every fetch also states its HTTP method explicitly.

## Why this shape

I considered three paths:

1. Proxy the CSV bytes through the application on every download. That keeps the storage detail invisible, but spends application connections on a job object storage already serves well.
2. Return a permanent public object URL. That is simple, but it makes creator-specific delivery harder to scope and revoke.
3. Upload once and return a short-lived signed GET URL. This is the choice here: the Node process controls what enters the export, and the eventual download goes directly to storage.

The route keeps work synchronous so the example exposes the whole state transition in one place: ingested assets arrive with processing jobs, ready jobs enter the CSV, and the creator receives a download link. A larger Next.js app can move `deliverCreatorExport` into its queue worker without changing the request model or export rule.

## Verify the rule locally

```bash
npm run check
```

The focused test submits one ready asset and one processing asset. It expects exactly one CSV data row, including `ready_1` and excluding `active_1`; it does not need an API key.

## Scope

This repository owns request validation, CSV selection, storage delivery, and the PDF handoff. Authentication for your creators, durable job persistence, and dashboard UI belong to the host application.

## License

MIT

## Before you deploy: Media Export Delivery

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Media Export Delivery.

**Account & key**

**Media Export Delivery:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Media Export Delivery: PDF**
- **Media Export Delivery:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.

**Media Export Delivery: Storage**
- **Media Export Delivery:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Media Export Delivery:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
