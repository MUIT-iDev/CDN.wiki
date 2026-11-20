### **How To Use CDN**

*   **Topics**
    *   [What is Mahidol Media CDN?](#what-is-mahidol-media-cdn)
    *   [Server REST Detail](#server-rest-detail)
    *   [Overall REST Endpoints](#overall-rest-endpoints)
    *   [Use Cases & Step-by-Step Flows](#use-cases--step-by-step-flows)
        *   [Case 1: Pull CDN — ดึงไฟล์จาก URL ภายนอกมาแคช](#case-1-pull-cdn--ดึงไฟล์จาก-url-ภายนอกมาแคช)
        *   [Case 2: Retrieval — ดึงไฟล์ไปแสดงผลด้วย Short ID](#case-2-retrieval--ดึงไฟล์ไปแสดงผลด้วย-short-id)
        *   [Case 3: Push CDN — อัปโหลดไฟล์ขนาดเล็ก (< 100 MB)](#case-3-push-cdn--อัปโหลดไฟล์ขนาดเล็ก--100-mb)
        *   [Case 4: Push CDN — อัปโหลดไฟล์ขนาดใหญ่ (> 100 MB)](#case-4-push-cdn--อัปโหลดไฟล์ขนาดใหญ่--100-mb)
        *   [Case 5: Private Mode & HMAC-SHA256 Signed URL](#case-5-private-mode--hmac-sha256-signed-url)
        *   [Case 6: ลบไฟล์ (Self-Service & Admin)](#case-6-ลบไฟล์-self-service--admin)
        *   [Case 7: Admin Catalog & System Monitoring](#case-7-admin-catalog--system-monitoring)
        *   [Case 8: ทดสอบใช้งานผ่านหน้าเว็บ (GUI)](#case-8-ทดสอบใช้งานผ่านหน้าเว็บ-gui)
    *   [Supported File Types (Upload Allowlist)](#supported-file-types-upload-allowlist)
    *   [Diagnostic Headers](#diagnostic-headers)
    *   [Common Errors & Troubleshooting](#common-errors--troubleshooting)

---

*   ##### **What is Mahidol Media CDN?**
    **Hybrid Edge Media CDN & Storage Gateway** *(Converged Delivery & Storage Network)* — ระบบตัวกลางสำหรับ **จัดเก็บ (Store)**, **กระจายไฟล์ (Deliver)** และ **ควบคุมสิทธิ์การเข้าถึง (Secure)** ไฟล์สื่อ (รูปภาพ, วิดีโอ, เสียง, เอกสาร, ไฟล์บีบอัด)

    **ความสามารถหลัก:**
    1. **Pull CDN (Origin Fetch & Cache):** ดึงไฟล์จาก URL ภายนอกมาแคชอัตโนมัติพร้อมสร้าง Short ID
    2. **Push CDN (Direct Upload):** อัปโหลดไฟล์ขึ้นระบบได้ทั้งไฟล์เล็ก (< 100 MB) และไฟล์ขนาดใหญ่ (> 100 MB)
    3. **Access Control:** กำหนดสิทธิ์เป็น **Public** (ค่าเริ่มต้น) หรือ **Private** (ต้องใช้ HMAC-SHA256 Signed URL ที่มีวันหมดอายุ)
    4. **Self-Service & Admin Management:** เจ้าของไฟล์ลบไฟล์เองได้ด้วย `accessKey` และผู้ดูแลระบบสามารถค้นหา/จัดการไฟล์ผ่าน Catalog API

[(top)](#how-to-use-cdn)

---

*   ##### **Server REST Detail**
    *   Domain
        *   {domain}
    *   Protocol
        *   https
    *   Port
        *   443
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
| **Docs & Info** | `GET` | `/` | - | สถานะและข้อมูลเบื้องต้นของระบบ |
| **Docs & Info** | `GET` | `/version` | - | ประวัติเวอร์ชันและ Changelog |
| **Docs & Info** | `GET` | `/info` | `_refresh=1`, `_deep_sync=1` | สถานะระบบและประสิทธิภาพแคช |
| **Docs & Info** | `GET` | `/manual` | - | คู่มือ API แบบ Interactive |
| **Docs & Info** | `GET` | `/manual/upload` | - | หน้าเว็บสำหรับทดลองอัปโหลดไฟล์ |
| **Pull CDN** | `GET` | `/media` | Query: `data={base64_url}` | ดึงไฟล์จาก URL ภายนอกมาแคชและ Redirect ไป Short URL |
| **Pull CDN** | `POST` | `/media` | Query `data=...` หรือ JSON `{ data, visibility }` | สร้าง Short ID จาก URL ภายนอก |
| **Pull CDN** | `DELETE` | `/media` | Header: `Authorization: <ADMIN_API_KEY>`<br>Query: `data={base64_url}` | ลบแคชของ URL ภายนอก |
| **Delivery** | `GET` | `/media/{id}` | Query: `expires`, `sig` *(Private)*, `_repair=1` | ดึงไฟล์ด้วย Short ID (รองรับ alias `/image/{id}`) |
| **Push CDN** | `POST` | `/media` | Raw Binary + `Content-Type`<br>Query: `visibility=public\|private` | อัปโหลดไฟล์ขนาดเล็ก (< 100 MB) |
| **Push CDN** | `POST` | `/media/upload-ticket` | JSON `{ "visibility": "private" \| "public" }` | ขอ `presignedUrl` สำหรับอัปโหลดไฟล์ใหญ่ (> 100 MB) |
| **Management** | `DELETE` | `/media/{id}` | Query: `sig={hmac_sha256}` | ลบไฟล์ด้วยตัวเอง (Self-Service) |
| **Management** | `DELETE` | `/media/{id}` | Header: `Authorization: <ADMIN_API_KEY>` | ลบไฟล์โดยผู้ดูแลระบบ (Admin) |
| **Admin** | `GET` | `/admin/catalog` | Header: `Authorization: <ADMIN_API_KEY>`<br>Query: `limit`, `offset`, `app_source`, `visibility`, `status`, `sort` | ค้นหาและดูรายการไฟล์ทั้งหมดในระบบ |

[(top)](#how-to-use-cdn)

---

*   ##### **Use Cases & Step-by-Step Flows**

#### **Case 1: Pull CDN — ดึงไฟล์จาก URL ภายนอกมาแคช**
เหมาะสำหรับไฟล์ที่มี URL อยู่แล้วและต้องการให้ระบบช่วยแคชและย่อลิงก์ให้:
*   **ดึงไฟล์พร้อม Redirect ทันที:**
    ```http
    GET https://domain.name/media?data={base64_encoded_url}
    ```
*   **สร้าง Short ID ล่วงหน้า (คืนค่า JSON):**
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

#### **Case 2: Retrieval — ดึงไฟล์ไปแสดงผลด้วย Short ID**
*   **ไฟล์ Public:**
    ```http
    GET https://domain.name/media/{id}
    ```
    *(รองรับ alias `/image/{id}` และ `?_repair=1` กรณีต้องการซ่อมแซมแคช)*
*   **ไฟล์ Private:**
    ```http
    GET https://domain.name/media/{id}?expires={unix_epoch_seconds}&sig={hmac_sha256}
    ```

---

#### **Case 3: Push CDN — อัปโหลดไฟล์ขนาดเล็ก (< 100 MB)**
อัปโหลด Raw Binary โดยตรงในคำสั่งเดียว (ค่าเริ่มต้นเป็น `public` หรือระบุ `?visibility=private`):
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
    > **เก็บ `accessKey` ไว้ให้ดี** — ใช้เป็น Secret สำหรับสร้าง Signed URL (กรณี Private) และใช้ลบไฟล์ด้วยตัวเอง (`DELETE`)

---

#### **Case 4: Push CDN — อัปโหลดไฟล์ขนาดใหญ่ (> 100 MB)**
ไฟล์ที่ใหญ่กว่า 100 MB ให้ใช้วิธีขอ Upload Ticket (2 ขั้นตอน):
1. **Step 1 — ขอ `presignedUrl`:**
    ```javascript
    const ticketRes = await fetch('https://domain.name/media/upload-ticket', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ visibility: 'private' })
    });
    const { id, accessKey, presignedUrl } = await ticketRes.json();
    ```
2. **Step 2 — อัปโหลดไฟล์ตรงไปยัง `presignedUrl`:**
    ```javascript
    await fetch(presignedUrl, {
      method: 'PUT',
      headers: { 'Content-Type': 'video/mp4' },
      body: largeFileBlob
    });
    ```

---

#### **Case 5: Private Mode & HMAC-SHA256 Signed URL**
ไม่ต้องส่ง `accessKey` ผ่านเครือข่าย แต่ใช้ `accessKey` เป็น Secret Key สร้างลายเซ็น **HMAC-SHA256 (Hex Digest)**:
*   **รูปแบบข้อความสำหรับ Private GET:** `id=<id>&expires=<unix_epoch_seconds>`
*   **รูปแบบข้อความสำหรับ Self-Service DELETE:** `id=<id>`

```javascript
// ตัวอย่าง Node.js: สร้าง Signed URL ที่มีอายุ 10 นาที (+600 วินาที)
import crypto from 'crypto';

const id = '7QMw';
const accessKey = 'your-file-access-key';
const expires = Math.floor(Date.now() / 1000) + 600;

// 1. สำหรับเปิดดูไฟล์ Private
const sigGet = crypto
  .createHmac('sha256', accessKey)
  .update(`id=${id}&expires=${expires}`)
  .digest('hex');
const privateUrl = `https://domain.name/media/${id}?expires=${expires}&sig=${sigGet}`;

// 2. สำหรับลบไฟล์ด้วยตัวเอง
const sigDelete = crypto
  .createHmac('sha256', accessKey)
  .update(`id=${id}`)
  .digest('hex');
const deleteUrl = `https://domain.name/media/${id}?sig=${sigDelete}`;
```

---

#### **Case 6: ลบไฟล์ (Self-Service & Admin)**
*   **เจ้าของไฟล์ลบเอง (Self-Service):**
    ```http
    DELETE https://domain.name/media/{id}?sig={hmac_sha256}
    ```
*   **ผู้ดูแลระบบลบ (Admin):**
    ```http
    DELETE https://domain.name/media/{id}
    Authorization: <ADMIN_API_KEY>
    ```

---

#### **Case 7: Admin Catalog & System Monitoring**
สำหรับผู้ดูแลระบบในการค้นหาและตรวจสอบรายการไฟล์ทั้งหมด (`Authorization: <ADMIN_API_KEY>`):
*   **Pagination:** `limit` (ค่าเริ่มต้น `50`, สูงสุด `1000`, ใส่ `0` เพื่อดูจำนวนรวมอย่างเดียว), `offset` (ค่าเริ่มต้น `0`)
*   **Filters:** `app_source`, `visibility` (`public` | `private`), `status` (`active` | `deleted`)
*   **Multi-level Sorting (`sort`):** เรียงลำดับความสำคัญจากซ้ายไปขวาด้วยเครื่องหมายจุลภาค (`newest`, `oldest`, `popular`, `largest`, `recent_view`)
*   **ตัวอย่าง:**
    *   `GET /admin/catalog?limit=20&visibility=private&sort=popular`
    *   `GET /admin/catalog?app_source=app.domain.name&sort=popular,largest`
    *   `GET /admin/catalog?status=deleted&sort=newest`

---

#### **Case 8: ทดสอบใช้งานผ่านหน้าเว็บ (GUI)**
*   คู่มือ API: `https://domain.name/manual`
*   หน้าทดลองอัปโหลดแบบ Drag-and-Drop: `https://domain.name/manual/upload`

[(top)](#how-to-use-cdn)

---

*   ##### **Supported File Types (Upload Allowlist)**
    ระบบบล็อกไฟล์ที่อาจก่อให้เกิด XSS (เช่น HTML, SVG, JS) โดยอนุญาตเฉพาะ MIME Types ต่อไปนี้:
    *   **Images:** `image/jpeg`, `image/png`, `image/gif`, `image/webp`, `image/avif`, `image/heic`, `image/bmp`, `image/tiff`
    *   **Video:** `video/mp4`, `video/webm`, `video/quicktime`, `video/x-msvideo`, `video/x-matroska`
    *   **Audio:** `audio/mpeg`, `audio/wav`, `audio/ogg`, `audio/mp4`, `audio/aac`
    *   **Documents & Text:** `application/pdf`, `text/plain`, `text/csv`, MS Word / Excel / PowerPoint (`.doc`, `.docx`, `.xls`, `.xlsx`, `.ppt`, `.pptx`)
    *   **Archives & Binary:** `application/zip`, `application/x-zip-compressed`, `application/x-rar-compressed`, `application/vnd.rar`, `application/x-7z-compressed`, `application/gzip`, `application/x-tar`, `application/octet-stream`

[(top)](#how-to-use-cdn)

---

*   ##### **Diagnostic Headers**
    *   `X-CDN-Cache`: สถานะ Cache (`HIT`, `MISS`)
    *   `X-Service-Version`: เวอร์ชันของระบบที่ให้บริการ
    *   `X-Image-Id`: Unified Base62 Media ID ของไฟล์

[(top)](#how-to-use-cdn)

---

*   ##### **Common Errors & Troubleshooting**

| HTTP Status | สาเหตุที่เป็นไปได้ | วิธีแก้ไข |
| :--- | :--- | :--- |
| **400 Bad Request** | ข้อมูลที่ส่งมาไม่ครบ, รูปแบบ JSON/Header ไม่ถูกต้อง, หรือ MIME Type ไม่อยู่ใน Allowlist | ตรวจสอบ `Content-Type`, Body และชนิดไฟล์ที่อนุญาต |
| **403 Forbidden** | ไฟล์เป็น Private แต่ไม่ได้แนบ `expires`/`sig`, ลายเซ็นผิด, หรือ URL หมดอายุแล้ว | สร้าง Signed URL ใหม่ด้วย `accessKey` และรูปแบบข้อความที่ถูกต้อง |
| **404 Not Found** | ไม่พบไฟล์จาก `id` ที่ระบุ | ตรวจสอบ `id` ว่าถูกต้องและยังไม่ถูกลบ |
| **413 Payload Too Large** | ส่งไฟล์ขนาดเกิน 100 MB เข้า `POST /media` โดยตรง | เปลี่ยนไปใช้ `POST /media/upload-ticket` (Case 4) แทน |

[(top)](#how-to-use-cdn)
