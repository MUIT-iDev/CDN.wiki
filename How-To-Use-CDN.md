### **How To Use CDN**

*   **Topics**
    *   [What is Mahidol Media CDN?](#what-is-mahidol-media-cdn)
    *   [Server REST Detail](#server-rest-detail)
    *   [Overall REST Endpoints](#overall-rest-endpoints)
    *   [Use Cases & Step-by-Step Flows](#use-cases--step-by-step-flows)
        *   [Case 1: Pull CDN — Fetch & Cache External URLs](#case-1-pull-cdn--fetch--cache-external-urls)
        *   [Case 2: Retrieval — Fetch Media by Short ID](#case-2-retrieval--fetch-media-by-short-id)
        *   [Case 3: Push CDN — Small File Upload (< 100 MB)](#case-3-push-cdn--small-file-upload--100-mb)
        *   [Case 4: Push CDN — Large File Upload (> 100 MB)](#case-4-push-cdn--large-file-upload--100-mb)
        *   [Case 5: Private Mode & HMAC-SHA256 Signed URL](#case-5-private-mode--hmac-sha256-signed-url)
        *   [Case 6: File Deletion (Self-Service & Admin)](#case-6-file-deletion-self-service--admin)
        *   [Case 7: Admin Catalog & System Monitoring](#case-7-admin-catalog--system-monitoring)
        *   [Case 8: Interactive Web Testing (GUI)](#case-8-interactive-web-testing-gui)
    *   [Supported File Types (Upload Allowlist)](#supported-file-types-upload-allowlist)
    *   [Integration Best Practices (Database & Backend Design)](#integration-best-practices-database--backend-design)
    *   [Diagnostic Headers](#diagnostic-headers)
    *   [Common Errors & Troubleshooting](#common-errors--troubleshooting)

---

*   ##### **What is Mahidol Media CDN?**
    **Hybrid Edge Media CDN & Storage Gateway** *(Converged Delivery & Storage Network)* — A unified gateway for **storing**, **delivering**, and **securing** media assets (images, videos, audio, documents, and archives).

    **Key Capabilities:**
    1. **Pull CDN (Origin Fetch & Cache):** Automatically fetches and caches media from external URLs while generating a Short ID.
    2. **Push CDN (Direct Upload):** Supports direct uploads for both small files (< 100 MB) and large files (> 100 MB).
    3. **Access Control:** Supports **Public** (default) and **Private** visibility (enforced via expiring HMAC-SHA256 Signed URLs).
    4. **Self-Service & Admin Management:** File owners can delete their own files using their `accessKey`, while administrators can query and manage assets via the Catalog API.

[(top)](#how-to-use-cdn)

---

*   ##### **Server REST Detail**
    *   Domain
        *   {domain}
    *   Protocol
        *   https
    *   Exp.
        *   `https://domain.name`
    *   API Manual
        *   `https://domain.name/manual`
    *   Interactive Upload GUI
        *   `https://domain.name/manual/upload`

[(top)](#how-to-use-cdn)

---

*   ##### **Overall REST Endpoints**

| Category | Method | Endpoint | Auth / Query / Body | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Docs & Info** | `GET` | `/` | - | Service status and basic info |
| **Docs & Info** | `GET` | `/version` | - | Version history and changelog |
| **Docs & Info** | `GET` | `/info` | `_refresh=1`, `_deep_sync=1` | System health and cache performance |
| **Docs & Info** | `GET` | `/manual` | - | Interactive API Manual |
| **Docs & Info** | `GET` | `/manual/upload` | - | Interactive Upload GUI |
| **Pull CDN** | `GET` | `/media` | Query: `data={base64_url}` | Fetch and cache external URL, then redirect to Short URL |
| **Pull CDN** | `POST` | `/media` | Query `data=...` or JSON `{ data, visibility }` | Generate a Short ID for an external URL |
| **Pull CDN** | `DELETE` | `/media` | Header: `Authorization: <ADMIN_API_KEY>`<br>Query: `data={base64_url}` | Purge cached external URL |
| **Delivery** | `GET` | `/media/{id}` | Query: `expires`, `sig` *(Private only)* | Retrieve media by Short ID |
| **Push CDN** | `POST` | `/media` | Raw Binary + `Content-Type`<br>Query: `visibility=public\|private` | Upload small files (< 100 MB) |
| **Push CDN** | `POST` | `/media/upload-ticket` | JSON `{ "visibility": "private" \| "public" }` | Request a `presignedUrl` for large file uploads (> 100 MB) |
| **Management** | `DELETE` | `/media/{id}` | Query: `sig={hmac_sha256}` | Self-service file deletion |
| **Management** | `DELETE` | `/media/{id}` | Header: `Authorization: <ADMIN_API_KEY>` | Admin file deletion |
| **Admin** | `GET` | `/admin/catalog` | Header: `Authorization: <ADMIN_API_KEY>`<br>Query: `limit`, `offset`, `app_source`, `visibility`, `status`, `sort` | Query and list all assets in the system |

[(top)](#how-to-use-cdn)

---

*   ##### **Use Cases & Step-by-Step Flows**

#### **Case 1: Pull CDN — Fetch & Cache External URLs**
Ideal when you already have an external media URL and want the CDN to cache it and provide a short URL:
*   **Fetch and Redirect Immediately:**
    ```http
    GET https://domain.name/media?data={base64_encoded_url}
    ```
*   **Pre-generate Short ID (Returns JSON):**
    ```http
    POST https://domain.name/media
    Content-Type: application/json

    {
      "data": "aHR0cHM6Ly9leGFtcGxlLmNvbS9waG90by5qcGc=",
      "visibility": "private"
    }
    ```
    *   **Response:** `{ "status": "success", "id": "...", "accessKey": "..." }`

---

#### **Case 2: Retrieval — Fetch Media by Short ID**
*   **Public File:**
    ```http
    GET https://domain.name/media/{id}
    ```
*   **Private File:**
    ```http
    GET https://domain.name/media/{id}?expires={unix_epoch_seconds}&sig={hmac_sha256}
    ```

---

#### **Case 3: Push CDN — Small File Upload (< 100 MB)**
Upload raw binary directly in a single request (defaults to `public`, or pass `?visibility=private`):
*   **Request:**
    ```javascript
    const res = await fetch('https://domain.name/media?visibility=public', {
      method: 'POST',
      headers: { 'Content-Type': 'image/jpeg' },
      body: fileBlob // Raw binary
    });
    const data = await res.json();
    // { "id": "...", "accessKey": "...", "url": "..." }
    ```
    > [!IMPORTANT]
    > **Store `accessKey` securely** — It is required as the secret key for generating Signed URLs (for Private files) and for self-service deletion (`DELETE`).

---

#### **Case 4: Push CDN — Large File Upload (> 100 MB)**
For files larger than 100 MB, use the 2-step Upload Ticket flow:
1. **Step 1 — Request `presignedUrl`:**
    ```javascript
    const ticketRes = await fetch('https://domain.name/media/upload-ticket', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ visibility: 'private' })
    });
    const { id, accessKey, presignedUrl } = await ticketRes.json();
    ```
2. **Step 2 — Upload file directly to `presignedUrl`:**
    ```javascript
    await fetch(presignedUrl, {
      method: 'PUT',
      headers: { 'Content-Type': 'video/mp4' },
      body: largeFileBlob
    });
    ```

---

#### **Case 5: Private Mode & HMAC-SHA256 Signed URL**
Never send `accessKey` over the network. Instead, use `accessKey` as the secret key to compute an **HMAC-SHA256 (Hex Digest)** signature:
*   **Private GET message format:** `id=<id>&expires=<unix_epoch_seconds>`
*   **Self-Service DELETE message format:** `id=<id>`

```javascript
// Node.js example: Generate a Signed URL valid for 10 minutes (+600 seconds)
import crypto from 'crypto';

const id = '7QMw';
const accessKey = 'your-file-access-key';
const expires = Math.floor(Date.now() / 1000) + 600;

// 1. For retrieving a Private file
const sigGet = crypto
  .createHmac('sha256', accessKey)
  .update(`id=${id}&expires=${expires}`)
  .digest('hex');
const privateUrl = `https://domain.name/media/${id}?expires=${expires}&sig=${sigGet}`;

// 2. For self-service deletion
const sigDelete = crypto
  .createHmac('sha256', accessKey)
  .update(`id=${id}`)
  .digest('hex');
const deleteUrl = `https://domain.name/media/${id}?sig=${sigDelete}`;
```

---

#### **Case 6: File Deletion (Self-Service & Admin)**
*   **Self-Service Deletion (Owner):**
    ```http
    DELETE https://domain.name/media/{id}?sig={hmac_sha256}
    ```
*   **Admin Deletion:**
    ```http
    DELETE https://domain.name/media/{id}
    Authorization: <ADMIN_API_KEY>
    ```

---

#### **Case 7: Admin Catalog & System Monitoring**
For administrators to query and monitor all stored assets (`Authorization: <ADMIN_API_KEY>`):
*   **Pagination:** `limit` (default `50`, max `1000`, `0` returns total count only), `offset` (default `0`)
*   **Filters:** `app_source`, `visibility` (`public` | `private`), `status` (`active` | `deleted`)
*   **Multi-level Sorting (`sort`):** Comma-separated values with left-to-right priority (`newest`, `oldest`, `popular`, `largest`, `recent_view`)
*   **Examples:**
    *   `GET /admin/catalog?limit=20&visibility=private&sort=popular`
    *   `GET /admin/catalog?app_source=app.domain.name&sort=popular,largest`
    *   `GET /admin/catalog?status=deleted&sort=newest`

---

#### **Case 8: Interactive Web Testing (GUI)**
*   API Manual: `https://domain.name/manual`
*   Drag-and-Drop Upload Tester: `https://domain.name/manual/upload`

[(top)](#how-to-use-cdn)

---

*   ##### **Supported File Types (Upload Allowlist)**
    Potentially malicious file types (e.g., HTML, SVG, JS) are strictly blocked to prevent XSS attacks. Allowed MIME types:
    *   **Images:** `image/jpeg`, `image/png`, `image/gif`, `image/webp`, `image/avif`, `image/heic`, `image/bmp`, `image/tiff`
    *   **Video:** `video/mp4`, `video/webm`, `video/quicktime`, `video/x-msvideo`, `video/x-matroska`
    *   **Audio:** `audio/mpeg`, `audio/wav`, `audio/ogg`, `audio/mp4`, `audio/aac`
    *   **Documents & Text:** `application/pdf`, `text/plain`, `text/csv`, MS Word / Excel / PowerPoint (`.doc`, `.docx`, `.xls`, `.xlsx`, `.ppt`, `.pptx`)
    *   **Archives & Binary:** `application/zip`, `application/x-zip-compressed`, `application/x-rar-compressed`, `application/vnd.rar`, `application/x-7z-compressed`, `application/gzip`, `application/x-tar`, `application/octet-stream`

[(top)](#how-to-use-cdn)

---

*   ##### **Integration Best Practices (Database & Backend Design)**
    When building an application that integrates with Mahidol Media CDN (supporting both Public and Private files), **keep your frontend decoupled from CDN internals**:
    *   Use your own internal `id` (GUID/UUID) across your frontend and business logic.
    *   Store `cdnId` and `cdnKey` (`accessKey`) **strictly on your backend**—never expose `cdnKey` to the frontend.

    **Recommended Database Table (`MediaAssets`):**

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | `GUID / UUID` | Internal Primary Key used by your frontend and APIs |
| `name` | `string` | Original filename (for display or download headers) |
| `mimeType` | `string` | File MIME type (e.g., `image/png`, `application/pdf`) |
| `sizeByte` | `bigint (int64)` | File size in bytes *(use 64-bit integer to support files > 2 GB)* |
| `isPublic` | `boolean` | Visibility flag (`true` = Public, `false` = Private) |
| `cdnId` | `string` | Short ID returned by the CDN |
| `cdnKey` | `string` | `accessKey` returned by the CDN *(store securely on backend only)* |
| `ownerId` | `GUID / string` | User/owner ID for authorization checks before signing or deleting |
| `status` | `string / enum` | `pending` \| `active` \| `deleted` *(essential for 2-step large uploads)* |
| `createdAt` | `datetime` | Upload timestamp |
| `deletedAt` | `datetime?` | Soft-delete timestamp (nullable) |

    **Recommended Backend Flow:**
    1. **Upload:** Frontend uploads to your backend (or requests a ticket via your backend). Backend saves the record with `cdnId` and `cdnKey` (if using `/media/upload-ticket`, save as `pending` first, then update to `active` after the `PUT` completes) and returns only your internal `id` to the frontend.
    2. **View / Download:** Frontend requests `GET /api/files/{id}` on your backend. Your backend checks `ownerId` / permissions, then:
       - If `isPublic === true`: returns/redirects to `https://domain.name/media/{cdnId}`.
       - If `isPublic === false`: generates a short-lived HMAC-SHA256 Signed URL using `cdnKey` and returns/redirects to it.
    3. **Delete:** Frontend calls `DELETE /api/files/{id}` on your backend. Backend verifies permissions, computes the `DELETE` signature using `cdnKey`, calls `DELETE https://domain.name/media/{cdnId}?sig=...`, and marks `status = deleted`.

[(top)](#how-to-use-cdn)

---

*   ##### **Diagnostic Headers**
    *   `X-CDN-Cache`: Cache status (`HIT`, `MISS`)
    *   `X-Service-Version`: Current service version
    *   `X-Image-Id`: Unified Base62 Media ID

[(top)](#how-to-use-cdn)

---

*   ##### **Common Errors & Troubleshooting**

| HTTP Status | Possible Cause | Resolution |
| :--- | :--- | :--- |
| **400 Bad Request** | Missing parameters, invalid JSON/header format, or disallowed MIME type | Verify `Content-Type`, request body, and allowed file types |
| **403 Forbidden** | Missing `expires`/`sig` for a Private file, invalid signature, or expired URL | Regenerate the Signed URL using the correct `accessKey` and message format |
| **404 Not Found** | File not found for the given `id` | Verify that the `id` is correct and has not been deleted |
| **413 Payload Too Large** | File larger than 100 MB sent directly to `POST /media` | Use `POST /media/upload-ticket` (Case 4) instead |

[(top)](#how-to-use-cdn)
