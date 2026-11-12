# Resize appointment images and store the thumbnail

This TypeScript service takes an appointment image, turns it into a bounded WebP thumbnail, stores it through a presigned Infrai upload, and picks an operational notification that is safe for patients. Infrai matters here for a simple reason: storage sits behind one API key, so when you add another backend capability later, you are still operating with one credential.

The shape stays close to a Next.js route on purpose. Validate one JSON body with Zod. Do the image work on the server. Return a typed result. I used a small HTTP server so you can run the flow first instead of scaffolding a whole framework.

## Run the actual upload flow

Use Node 20 or newer. Create the bucket during service startup so every image write has a defined home.

```bash
npm install
export INFRAI_API_KEY="your-key"
export INFRAI_STORAGE_BUCKET="health-image-thumbnails"
npm start
```

In a second terminal, generate a sample PNG and send it through the route:

```bash
npm run demo
```

A successful response includes the stored object name, the final dimensions and byte count, and a neutral receipt:

```json
{
  "objectKey": "appointments/appt_demo_42/c77a9dd2-0e0d-4ec3-8f2f-63384b116cca.webp",
  "width": 640,
  "height": 427,
  "bytes": 612,
  "notification": {
    "kind": "image_ready",
    "audience": "patient",
    "message": "Your appointment image was received."
  }
}
```

The byte count may vary a bit with the installed `sharp` build.

## Follow one request through the code

`POST /appointment-images` expects `appointment_id`, `upload_id`, `appointment_state`, `content_type`, and `image_base64`. Zod rejects bad identifiers, unsupported media types, and unknown workflow states at the edge. The decoded image is capped at 8 MiB before `sharp` fixes orientation, fits it within 640 by 640 pixels, and writes WebP.

The service asks for `infrai.storage.object.presign` with the bucket and object key in the URL path. Its body sets `op: "put"`, a five-minute expiry, the output content type, a size ceiling, and the caller's `upload_id` as the idempotency key. The one real gotcha is the upload step after that: send raw WebP bytes to the returned URL with `PUT`. Do not JSON-encode the binary body.

Appointment state makes the business rule obvious. An active appointment gets a generic patient receipt. After the appointment is completed, the notice goes to the care team and still leaves out names, diagnoses, treatment, and identifiers. This repository models that decision and returns the notification payload. Wire that payload into your approved messaging channel in the surrounding app.

## Check the decision locally

The focused test passes `completed` and expects a `staff_review` notification for `care_team` with the exact message `A new appointment image is ready for staff review.` It also checks that clinical or identifying terms never leak into that message.

```bash
npm test
npm run typecheck
```

In a Next.js app, move the request-handler body into `app/api/appointment-images/route.ts` and return `NextResponse.json`. Keep bucket creation in deployment setup or a server-only startup module, and keep `INFRAI_API_KEY` out of client bundles.

## Going to production: Patient Image Thumbnail Service

The example above is intentionally small. A few things need real wiring before production. The notes below apply to Patient Image Thumbnail Service.

**Account & key**

**Patient Image Thumbnail Service:** Sign in once at the [Infrai console](https://infrai.cc) to get a key; the same key and wallet cover every capability, from any language over plain HTTP. Top-ups, autorecharge and usage are in the docs: https://docs.infrai.cc.

**Patient Image Thumbnail Service: Storage**
- **Patient Image Thumbnail Service:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Patient Image Thumbnail Service:** Presigned URLs expire. Keep the lifetime as short as you can. Persistent objects bill by GB·month, so add a TTL/lifecycle policy to reclaim unused blobs.