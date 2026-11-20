### **How To Use CDN**

*   **Topics**
    *   [What is Mahidol Media CDN?](#what-is-mahidol-media-cdn)
    *   [Server REST Detail](#server-rest-detail)
    *   [Overall REST Endpoints](#overall-rest-endpoints)
    *   [Use Cases & Step-by-Step Flows](#use-cases--step-by-step-flows)
        *   [Case 1: ดึงไฟล์ไปแสดงผล (Public Media)](#case-1-ดึงไฟล์ไปแสดงผล-public-media)
        *   [Case 2: อัปโหลดไฟล์ขนาดเล็ก (< 100 MB)](#case-2-อัปโหลดไฟล์ขนาดเล็ก--100-mb)
        *   [Case 3: อัปโหลดไฟล์ขนาดใหญ่ (> 100 MB)](#case-3-อัปโหลดไฟล์ขนาดใหญ่--100-mb)
        *   [Case 4: อัปโหลดไฟล์แบบส่วนตัว (Private Mode) & Signed URL](#case-4-อัปโหลดไฟล์แบบส่วนตัว-private-mode--signed-url)
        *   [Case 5: ลบไฟล์ด้วยตัวเอง (Self-Service Deletion)](#case-5-ลบไฟล์ด้วยตัวเอง-self-service-deletion)
        *   [Case 6: ทดสอบใช้งานผ่านหน้าเว็บ (GUI)](#case-6-ทดสอบใช้งานผ่านหน้าเว็บ-gui)
    *   [Diagnostic Headers](#diagnostic-headers)
    *   [Common Errors & Troubleshooting](#common-errors--troubleshooting)

---

*   ##### **What is Mahidol Media CDN?**
    **Hybrid Edge Media CDN & Storage Gateway** *(Converged Delivery & Storage Network)* — ระบบตัวกลางสำหรับ **จัดเก็บ (Store)**, **กระจายไฟล์ (Deliver)** และ **ควบคุมสิทธิ์การเข้าถึง (Secure)** ไฟล์สื่อ (รูปภาพ, วิดีโอ, เอกสาร)

    **คุณสามารถใช้ทำอะไรได้บ้าง?**
    1. **Serve & Cache (Pull):** เรียกดูไฟล์ผ่าน URL สั้นๆ ด้วย Unified ID (Base62 ความยาว 22 ตัวอักษร) ระบบจะดึงและแคชให้อัตโนมัติ
    2. **Upload (Push):** อัปโหลดไฟล์ขึ้นระบบได้ทั้งไฟล์เล็ก (< 100 MB) และไฟล์ขนาดใหญ่ (> 100 MB)
    3. **Access Control:** กำหนดให้ไฟล์เป็น **Public** (ใครก็เปิดดูได้) หรือ **Private** (ต้องมี Signed URL ที่ไม่หมดอายุจึงจะเปิดดูได้)
    4. **Self-Service Delete:** เจ้าของไฟล์สามารถลบไฟล์ของตัวเองได้ตลอดเวลาโดยใช้ `accessKey` ที่ได้รับตอนอัปโหลด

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

| Category | Method | Endpoint | Query / Body | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Docs & Info** | `GET` | `/` | - | สถานะและข้อมูลเบื้องต้นของระบบ |
| **Docs & Info** | `GET` | `/version` | - | เวอร์ชันปัจจุบันของระบบ |
| **Docs & Info** | `GET` | `/info` | `_refresh=1`, `_deep_sync=1` | ข้อมูลระบบและสถิติการใช้งาน |
| **Docs & Info** | `GET` | `/manual` | - | คู่มือ API แบบ Interactive |
| **Docs & Info** | `GET` | `/manual/upload` | - | หน้าเว็บสำหรับทดลองอัปโหลดไฟล์ |
| **Delivery (Pull)** | `GET` | `/media/{id}` | `expires`, `sig` *(Private)*, `_repair=1` | ดึงไฟล์สื่อด้วย Unified ID (รองรับ alias `/image/{id}`, `/media/image/{id}`) |
| **Delivery (Pull)** | `GET` | `/media` | `data=...` | ดึงไฟล์จาก Origin ผ่าน `data` parameter (รองรับ alias `/image`) |
| **Upload (Push)** | `POST` | `/media` | Raw Binary + `Content-Type`<br>Query: `visibility=public\|private`, `data` | อัปโหลดไฟล์ขนาดเล็ก (< 100 MB) (รองรับ alias `/media/image`) |
| **Upload (Push)** | `POST` | `/media/upload-ticket` | JSON `{ filename, contentType }`<br>Query: `visibility=public\|private` | ขอ Presigned URL สำหรับอัปโหลดไฟล์ใหญ่ (> 100 MB) |
| **Management** | `DELETE` | `/media/{id}` | Query: `expires`, `sig` | ลบไฟล์ด้วยตัวเอง (Signed URL) |
| **Management** | `DELETE` | `/media` | Query: `data=...` | ลบไฟล์ที่อ้างอิงด้วย `data` parameter |
| **Admin** | `GET` | `/admin/catalog` | `limit`, `offset`, `app_source`, `visibility`, `status`, `sort` | ดูรายการไฟล์ทั้งหมดในระบบ (Catalog) |
| **Admin** | `POST` | `/admin/sync-page` | - | ซิงค์ข้อมูล Catalog |

[(top)](#how-to-use-cdn)

---

*   ##### **Use Cases & Step-by-Step Flows**

#### **Case 1: ดึงไฟล์ไปแสดงผล (Public Media & Origin Pull)**
เหมาะสำหรับรูปภาพหรือไฟล์ที่ต้องการนำไปฝังในเว็บ/แอป (`<img src="...">` หรือดาวน์โหลดโดยตรง)
*   **แบบใช้ Unified ID:**
    ```http
    GET https://domain.name/media/{id}
    ```
    *(รองรับ alias `/image/{id}` และ `/media/image/{id}` รวมถึง `?_repair=1` กรณีต้องการซ่อมแซมไฟล์ที่แคชมีปัญหา)*
*   **แบบใช้ `data` parameter (Origin Pull):**
    ```http
    GET https://domain.name/media?data={encoded_data}
    ```
    *(รองรับ alias `/image?data=...`)*
*   **Response:**
    *   `200 OK` พร้อมไฟล์เนื้อหาจริง และ Header `X-CDN-Cache`, `X-Image-Id`

---

#### **Case 2: อัปโหลดไฟล์ขนาดเล็ก (< 100 MB)**
เหมาะสำหรับรูปภาพ โปรไฟล์ หรือไฟล์ขนาดไม่เกิน 100 MB ที่ต้องการอัปโหลดในคำสั่งเดียว
*   **Request:**
    ```javascript
    const res = await fetch('https://domain.name/media', {
      method: 'POST',
      headers: { 'Content-Type': 'image/png' },
      body: fileBlob // Raw binary
    });
    const data = await res.json();
    ```
*   **Response (`200 OK`):**
    ```json
    {
      "id": "4xK9mP2qR7vN8wL1zJ5bC3",
      "url": "https://domain.name/media/4xK9mP2qR7vN8wL1zJ5bC3",
      "accessKey": "secret-key-for-this-file"
    }
    ```
    > [!IMPORTANT]
    > **เก็บ `accessKey` ไว้ให้ดี** — ใช้สำหรับสร้าง Signed URL (กรณี Private) และใช้สำหรับลบไฟล์ (`DELETE /media/{id}`)

---

#### **Case 3: อัปโหลดไฟล์ขนาดใหญ่ (> 100 MB)**
หากไฟล์ใหญ่เกิน 100 MB **ห้าม** ส่งตรงมาที่ `POST /media` ให้ใช้วิธีขอตั๋วอัปโหลด (2 ขั้นตอน) แทน:

1. **Step 1 — ขอ Upload Ticket:**
    ```javascript
    const ticketRes = await fetch('https://domain.name/media/upload-ticket?visibility=public', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        filename: 'lecture-video.mp4',
        contentType: 'video/mp4'
      })
    });
    const { uploadUrl, id, accessKey } = await ticketRes.json();
    ```
2. **Step 2 — อัปโหลดไฟล์ตรงไปยัง `uploadUrl`:**
    ```javascript
    await fetch(uploadUrl, {
      method: 'PUT',
      headers: { 'Content-Type': 'video/mp4' },
      body: largeFileBlob
    });
    ```
    เมื่ออัปโหลดเสร็จ สามารถเรียกใช้งานไฟล์ผ่าน `https://domain.name/media/{id}` ได้ทันที

---

#### **Case 4: อัปโหลดไฟล์แบบส่วนตัว (Private Mode) & Signed URL**
เหมาะสำหรับเอกสารลับ, ไฟล์เฉพาะสมาชิก, หรือไฟล์ที่ต้องการจำกัดเวลาเข้าถึง

1. **ตอนอัปโหลด:** ระบุ `?visibility=private` (เช่น `POST /media/upload-ticket?visibility=private`)
2. **ตอนเรียกดู:** หากเรียก `GET /media/{id}` ตรงๆ จะได้ `403 Forbidden` ต้องแนบ **Signed URL** (`expires` + `sig`) ที่สร้างด้วย `HMAC-SHA256` โดยใช้ `accessKey` เป็น Secret:
    ```
    GET https://domain.name/media/{id}?expires={unix_timestamp}&sig={hmac_sha256_hex}
    ```
    *   `expires`: เวลาหมดอายุ (Unix Timestamp ในหน่วยวินาที)
    *   `sig`: ลายเซ็น HMAC-SHA256 ของข้อความที่กำหนดด้วย `accessKey`

---

#### **Case 5: ลบไฟล์ด้วยตัวเอง (Self-Service Deletion)**
เจ้าของไฟล์สามารถลบไฟล์ได้เองโดยไม่ต้องขอ Admin Key เพียงเซ็นคำขอ `DELETE` ด้วย `accessKey` ของไฟล์นั้น:
```http
DELETE https://domain.name/media/{id}?expires={unix_timestamp}&sig={hmac_sha256_hex}
```
*   **Response:** `200 OK` เมื่อลบสำเร็จ

---

#### **Case 6: ทดสอบใช้งานผ่านหน้าเว็บ (GUI)**
หากยังไม่อยากเขียนโค้ด สามารถทดลองใช้งานผ่านหน้าเว็บได้ทันที:
*   ดูรายการ Endpoint ทั้งหมด: `https://domain.name/manual`
*   ทดลองอัปโหลดไฟล์พร้อม Progress Bar: `https://domain.name/manual/upload`

[(top)](#how-to-use-cdn)

---

*   ##### **Diagnostic Headers**
    ทุก Response จะมี Header สำหรับตรวจสอบสถานะ:
    *   `X-CDN-Cache`: สถานะ Cache (`HIT`, `MISS`)
    *   `X-Service-Version`: เวอร์ชันของระบบที่ให้บริการ
    *   `X-Image-Id`: Unified Base62 Media ID ของไฟล์

[(top)](#how-to-use-cdn)

---

*   ##### **Common Errors & Troubleshooting**

| HTTP Status | สาเหตุที่เป็นไปได้ | วิธีแก้ไข |
| :--- | :--- | :--- |
| **400 Bad Request** | ข้อมูลที่ส่งมาไม่ครบ หรือรูปแบบ JSON/Header ไม่ถูกต้อง | ตรวจสอบ `Content-Type` และ Body ที่ส่ง |
| **403 Forbidden** | ไฟล์เป็น Private แต่ไม่ได้แนบ `expires`/`sig`, ลายเซ็นผิด, หรือ URL หมดอายุแล้ว | สร้าง Signed URL ใหม่ด้วย `accessKey` ที่ถูกต้องและยังไม่หมดอายุ |
| **404 Not Found** | ไม่พบไฟล์จาก `id` ที่ระบุ | ตรวจสอบ `id` (Base62 22 ตัวอักษร) ว่าถูกต้องและยังไม่ถูกลบ |
| **413 Payload Too Large** | ส่งไฟล์ขนาดเกิน 100 MB เข้า `POST /media` โดยตรง | เปลี่ยนไปใช้ `POST /media/upload-ticket` (Case 3) แทน |

[(top)](#how-to-use-cdn)
