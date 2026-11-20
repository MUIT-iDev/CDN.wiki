### **How To Use CDN**

*   **Topics**
    *   [System Overview & Concept](#system-overview--concept)
    *   [Server REST Detail](#server-rest-detail)
    *   [Overall REST Endpoints](#overall-rest-endpoints)
    *   [Pull CDN (Origin Pull)](#pull-cdn-origin-pull)
    *   [Push CDN (Direct Edge Upload)](#push-cdn-direct-edge-upload)
        *   [Small Files (< 100 MB): `POST /media`](#small-files--100-mb-post-media)
        *   [Large Files (> 100 MB to 5 TB): `POST /media/upload-ticket`](#large-files--100-mb-to-5-tb-post-mediaupload-ticket)
    *   [Security Model & Signed URLs](#security-model--signed-urls)
    *   [Self-Service Deletion](#self-service-deletion)
    *   [Diagnostic Headers](#diagnostic-headers)

---

*   ##### **System Overview & Concept**
    *   **Service Name:** Mahidol Media CDN (`cdn.mahidol.ac.th`)
    *   **Definition:** **Hybrid Edge Media CDN & Storage Gateway** *(Converged Delivery & Storage Network)*
    *   **Architecture:** Cloudflare Pages (`_worker.js`) + Cloudflare R2 (Edge Storage) + Cloudflare KV (Metadata & Fast Cache) + Analytics Engine
    *   **ID System:** Base62 (128-bit SHA-256 Hash), 22 characters, lifetime unique.

[(top)](#how-to-use-cdn)

---

*   ##### **Server REST Detail**
    *   **Domain:** `cdn.mahidol.ac.th`
    *   **Protocol:** `https`
    *   **Port:** `443`
    *   **Base URL:** `https://cdn.mahidol.ac.th`
    *   **API Manual:** `https://cdn.mahidol.ac.th/manual`
    *   **Swagger / Upload GUI:** `https://cdn.mahidol.ac.th/manual/upload`

[(top)](#how-to-use-cdn)

---

*   ##### **Overall REST Endpoints**

| Category | Method | Endpoint | Description |
| :--- | :--- | :--- | :--- |
| **System / Docs** | `GET` | `/` | Service status & version info |
| **System / Docs** | `GET` | `/version` | Current `SERVICE_VERSION` |
| **System / Docs** | `GET` | `/info` | Diagnostic & system info |
| **System / Docs** | `GET` | `/manual` | Interactive API Manual |
| **System / Docs** | `GET` | `/manual/upload` | Interactive Upload GUI |
| **Pull / Delivery** | `GET` | `/media/{id}` | Retrieve media by Unified Base62 ID (alias: `/image/{id}`) |
| **Push CDN** | `POST` | `/media` | Direct raw binary upload (< 100 MB) |
| **Push CDN** | `POST` | `/media/upload-ticket` | Request Presigned URL for direct-to-R2 upload (> 100 MB to 5 TB) |
| **Management** | `DELETE` | `/media/{id}` | Self-service deletion using Signed URL (`?expires=...&sig=...`) |

[(top)](#how-to-use-cdn)

---

*   ##### **Pull CDN (Origin Pull)**
    *   When a client requests `GET /media/{id}` (or `/image/{id}`) and the asset is not yet cached at the Edge:
        1. The Worker automatically pulls the asset from the internal Origin (Intra / Node-RED).
        2. Stores it in **Cloudflare R2** and **KV** for subsequent edge-fast delivery.
        3. Uses **Stale-While-Revalidate (SWR)** to refresh metadata/metrics in the background without blocking user requests.

[(top)](#how-to-use-cdn)

---

*   ##### **Push CDN (Direct Edge Upload)**

#### **Small Files (< 100 MB): `POST /media`**
*   Upload raw binary directly through the Cloudflare Worker.
*   Returns the generated Base62 `id` and `accessKey` (for private/deletion operations).

#### **Large Files (> 100 MB to 5 TB): `POST /media/upload-ticket`**
*   Requests a **Presigned URL** to upload directly to Cloudflare R2, bypassing Worker memory limits.
*   Optional query parameter: `?visibility=public` (default) or `?visibility=private`.

```javascript
// Example: Request upload ticket and upload directly to R2
const ticketRes = await fetch('https://cdn.mahidol.ac.th/media/upload-ticket?visibility=public', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ filename: 'video.mp4', contentType: 'video/mp4' })
});
const { uploadUrl, id, accessKey } = await ticketRes.json();

await fetch(uploadUrl, {
  method: 'PUT',
  headers: { 'Content-Type': 'video/mp4' },
  body: fileBlob
});
```

[(top)](#how-to-use-cdn)

---

*   ##### **Security Model & Signed URLs**
    *   **Key-Per-File:** Every uploaded file receives a unique `accessKey`.
    *   **Public Mode (Default):** Accessible directly via `GET /media/{id}`.
    *   **Private Mode:** Requires **HMAC-SHA256 Signed URL** (`?expires=...&sig=...`) generated using the file's `accessKey`.

[(top)](#how-to-use-cdn)

---

*   ##### **Self-Service Deletion**
    *   File owners can delete their own files without a Master Admin API Key by signing a `DELETE` request with the file's `accessKey`:
        *   `DELETE /media/{id}?expires={timestamp}&sig={hmac_sha256_signature}`

[(top)](#how-to-use-cdn)

---

*   ##### **Diagnostic Headers**
    *   Every response from `cdn.mahidol.ac.th` includes unified diagnostic headers:
        *   `X-CDN-Cache`: Cache status (`HIT`, `MISS`, etc.)
        *   `X-Service-Version`: Current Worker version (e.g., `1.17.22`)
        *   `X-Image-Id`: Unified Base62 Media ID

[(top)](#how-to-use-cdn)
