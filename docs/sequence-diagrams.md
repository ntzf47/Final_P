# Sequence Diagrams — ระบบยืม-คืนครุภัณฑ์ทางการแพทย์

---

## 1. Authentication — การยืนยันตัวตน

### 1.1 Login (เข้าสู่ระบบ)

```mermaid
sequenceDiagram
    actor User as 👤 ผู้ใช้
    participant Web as 🌐 Next.js Frontend
    participant API as ⚙️ Elysia API
    participant Redis as 🔴 Redis
    participant DB as 🐘 PostgreSQL

    User->>Web: กรอก username / password
    Web->>API: POST /api/auth/login<br/>{username, password}

    API->>Redis: ตรวจสอบ Rate Limit (IP-based)
    alt ถูก Rate Limit
        Redis-->>API: เกินจำนวนครั้ง
        API-->>Web: 429 Too Many Requests<br/>{retryAfter: seconds}
        Web-->>User: แสดงข้อความ "กรุณารอ..."
    end

    API->>DB: SELECT user WHERE username
    alt ไม่พบ user
        DB-->>API: null
        API-->>Web: 401 {error: "Invalid credentials"}
        Web-->>User: แสดงข้อความ "ชื่อผู้ใช้หรือรหัสผ่านไม่ถูกต้อง"
    end

    DB-->>API: user record
    API->>API: bcrypt.verify(password, hash)
    alt รหัสผ่านไม่ถูกต้อง
        API-->>Web: 401 {error: "Invalid credentials"}
        Web-->>User: แสดงข้อความ "ชื่อผู้ใช้หรือรหัสผ่านไม่ถูกต้อง"
    end

    alt ผู้ใช้ถูกระงับ
        API-->>Web: 403 {error: "Account banned"}
        Web-->>User: แสดงข้อความ "บัญชีถูกระงับ"
    end

    API->>API: สร้าง Access Token (JWT, 1 วัน)
    API->>API: สร้าง Refresh Token (JWT, 7 วัน)
    API->>Redis: SET session:{userId}:{tokenId}<br/>TTL 7 วัน
    API-->>Web: 200 {accessToken, user}<br/>+ Set-Cookie: refreshToken (httpOnly)
    Web->>Web: เก็บ accessToken ใน memory<br/>เก็บ hasRefreshToken ใน localStorage
    Web-->>User: Redirect ไปหน้า Dashboard
```

### 1.2 Token Refresh (ต่ออายุ Token)

```mermaid
sequenceDiagram
    actor User as 👤 ผู้ใช้
    participant Web as 🌐 Next.js Frontend
    participant API as ⚙️ Elysia API
    participant Redis as 🔴 Redis
    participant DB as 🐘 PostgreSQL

    User->>Web: เข้าใช้งาน (Access Token หมดอายุ)
    Web->>API: GET /api/some-endpoint<br/>Authorization: Bearer {expired-token}
    API-->>Web: 401 Unauthorized

    Web->>API: POST /api/auth/refresh<br/>Cookie: refreshToken
    API->>API: Verify Refresh Token (JWT)
    API->>Redis: GET session:{userId}:{tokenId}

    alt Session ไม่พบ / หมดอายุ
        Redis-->>API: null
        API-->>Web: 401 {error: "Invalid session"}
        Web-->>User: Redirect ไปหน้า Login
    end

    Redis-->>API: session valid
    API->>DB: SELECT user WHERE id
    DB-->>API: user record

    alt ผู้ใช้ถูกระงับ
        API-->>Web: 403 {error: "Account banned"}
        Web-->>User: Redirect ไปหน้า Login
    end

    API->>API: สร้าง Access Token ใหม่ (JWT, 1 วัน)
    API-->>Web: 200 {accessToken, user}
    Web->>Web: อัปเดต accessToken ใน memory
    Web->>API: Retry คำสั่งเดิมด้วย Token ใหม่
    API-->>Web: 200 ข้อมูลที่ร้องขอ
    Web-->>User: แสดงข้อมูล
```

### 1.3 Logout (ออกจากระบบ)

```mermaid
sequenceDiagram
    actor User as 👤 ผู้ใช้
    participant Web as 🌐 Next.js Frontend
    participant API as ⚙️ Elysia API
    participant Redis as 🔴 Redis

    User->>Web: คลิก "ออกจากระบบ"
    Web->>API: POST /api/auth/logout<br/>Authorization: Bearer {token}

    API->>Redis: SET blacklist:{accessToken}<br/>TTL 1 วัน
    API->>Redis: DEL session:{userId}:{tokenId}
    API-->>Web: 200 {message: "Logged out"}<br/>+ Clear-Cookie: refreshToken

    Web->>Web: ล้าง accessToken จาก memory<br/>ล้าง hasRefreshToken จาก localStorage
    Web-->>User: Redirect ไปหน้า Login
```

---

## 2. Equipment Management — จัดการครุภัณฑ์

### 2.1 List & Search Equipment (ค้นหาครุภัณฑ์)

```mermaid
sequenceDiagram
    actor User as 👤 เจ้าหน้าที่
    participant Web as 🌐 Next.js Frontend
    participant API as ⚙️ Elysia API
    participant DB as 🐘 PostgreSQL

    User->>Web: เปิดหน้ารายการครุภัณฑ์<br/>กรอกคำค้นหา / เลือกสถานะ

    Web->>API: GET /api/equipment?search=OXY&status=AVAILABLE&page=1&limit=20<br/>Authorization: Bearer {token}

    API->>API: ตรวจสอบ JWT
    API->>DB: SELECT equipment<br/>WHERE (name ILIKE '%OXY%' OR code ILIKE '%OXY%')<br/>AND status = 'AVAILABLE'<br/>INCLUDE category<br/>ORDER BY createdAt DESC<br/>SKIP 0 LIMIT 20
    DB-->>API: {items: [...], count: N}

    API-->>Web: 200 {success: true, data: {items, total, page, limit}}
    Web-->>User: แสดงตาราง + pagination
```

### 2.2 Create Equipment (เพิ่มครุภัณฑ์)

```mermaid
sequenceDiagram
    actor User as 👤 เจ้าหน้าที่
    participant Web as 🌐 Next.js Frontend
    participant API as ⚙️ Elysia API
    participant DB as 🐘 PostgreSQL

    User->>Web: เปิดฟอร์ม "เพิ่มครุภัณฑ์"
    Web->>API: GET /api/categories<br/>Authorization: Bearer {token}
    API->>DB: SELECT categories ORDER BY name
    DB-->>API: categories[]
    API-->>Web: 200 {data: categories[]}
    Web-->>User: แสดงฟอร์ม + dropdown หมวดหมู่

    User->>Web: กรอกข้อมูล + กด "บันทึก"
    Web->>API: POST /api/equipment<br/>{code: "OXY-001", name: "ถังออกซิเจน", categoryId, ...}

    API->>API: ตรวจสอบ JWT
    API->>DB: SELECT equipment WHERE code = 'OXY-001'

    alt รหัสซ้ำ
        DB-->>API: existing record
        API-->>Web: 400 {error: "Equipment code already exists"}
        Web-->>User: แสดงข้อความ "รหัสครุภัณฑ์ซ้ำ"
    end

    DB-->>API: null (ไม่ซ้ำ)
    API->>DB: INSERT equipment<br/>{code, name, categoryId, status: 'AVAILABLE', ...}
    DB-->>API: created equipment
    API-->>Web: 201 {success: true, data: equipment}
    Web-->>User: แสดง toast "บันทึกสำเร็จ"<br/>Redirect ไปหน้ารายการ
```

### 2.3 View Equipment Detail (ดูรายละเอียด)

```mermaid
sequenceDiagram
    actor User as 👤 เจ้าหน้าที่
    participant Web as 🌐 Next.js Frontend
    participant API as ⚙️ Elysia API
    participant DB as 🐘 PostgreSQL

    User->>Web: คลิกดูรายละเอียดครุภัณฑ์
    Web->>API: GET /api/equipment/{id}<br/>Authorization: Bearer {token}

    API->>API: ตรวจสอบ JWT
    API->>DB: SELECT equipment WHERE id<br/>INCLUDE category<br/>INCLUDE borrowingItems (last 10, with borrowing)<br/>INCLUDE maintenance (last 10)
    DB-->>API: equipment with relations

    API-->>Web: 200 {success: true, data: equipment}
    Web-->>User: แสดงรายละเอียด + ประวัติยืม + ประวัติซ่อม
```

### 2.4 Delete Equipment (ลบครุภัณฑ์ — Admin Only)

```mermaid
sequenceDiagram
    actor Admin as 👨‍💼 Admin
    participant Web as 🌐 Next.js Frontend
    participant API as ⚙️ Elysia API
    participant DB as 🐘 PostgreSQL

    Admin->>Web: คลิก "ลบ" ครุภัณฑ์
    Web->>API: DELETE /api/equipment/{id}<br/>Authorization: Bearer {admin-token}

    API->>API: ตรวจสอบ JWT + role = ADMIN
    API->>DB: SELECT borrowing WHERE equipmentId AND status = 'ACTIVE'

    alt มีการยืมอยู่
        DB-->>API: active borrowing found
        API-->>Web: 400 {error: "Cannot delete — currently borrowed"}
        Web-->>Admin: แสดงข้อความ "ไม่สามารถลบได้ มีการยืมอยู่"
    end

    DB-->>API: no active borrowing
    API->>DB: DELETE equipment WHERE id
    DB-->>API: deleted
    API-->>Web: 200 {success: true}
    Web-->>Admin: แสดง toast "ลบสำเร็จ"
```

---

## 3. Borrowing — ยืม-คืนครุภัณฑ์

### 3.1 Create Borrowing (สร้างรายการยืม)

```mermaid
sequenceDiagram
    actor Staff as 👩‍⚕️ เจ้าหน้าที่
    participant Web as 🌐 Next.js Frontend
    participant API as ⚙️ Elysia API
    participant DB as 🐘 PostgreSQL

    Staff->>Web: เปิดฟอร์ม "ยืมครุภัณฑ์" (4 ขั้นตอน)

    Note over Staff,Web: ขั้นตอนที่ 1 — ข้อมูลผู้ยืม<br/>ชื่อ, ที่อยู่, เบอร์โทร, ความสัมพันธ์

    Note over Staff,Web: ขั้นตอนที่ 2 — ข้อมูลผู้ป่วย<br/>ชื่อ, อายุ, อาการ, ที่อยู่

    Note over Staff,Web: ขั้นตอนที่ 3 — เลือกครุภัณฑ์

    Web->>API: GET /api/equipment?status=AVAILABLE&limit=100<br/>Authorization: Bearer {token}
    API->>DB: SELECT equipment WHERE status = 'AVAILABLE'
    DB-->>API: available equipment[]
    API-->>Web: 200 {data: {items: [...]}}
    Web-->>Staff: แสดงรายการครุภัณฑ์ที่พร้อมใช้

    Staff->>Web: เลือกครุภัณฑ์ + กำหนดวันคืน

    Note over Staff,Web: ขั้นตอนที่ 4 — ผู้ค้ำประกัน + เอกสาร

    Staff->>Web: อัปโหลดเอกสาร
    Web->>API: POST /api/upload (FormData)<br/>Authorization: Bearer {token}
    API->>API: ตรวจสอบไฟล์ (ขนาด ≤ 5MB, ประเภท JPEG/PNG/PDF)
    API-->>Web: 200 {data: {filename, url}}

    Staff->>Web: กด "บันทึก"
    Web->>API: POST /api/borrowing<br/>{borrowerTitle, borrowerName, ...,<br/>items: [{equipmentId, conditionOnLend}], ...}

    API->>API: ตรวจสอบ JWT

    loop ตรวจสอบทุกรายการครุภัณฑ์
        API->>DB: SELECT equipment WHERE id AND status = 'AVAILABLE'
        alt ครุภัณฑ์ไม่ว่าง
            DB-->>API: status ≠ AVAILABLE
            API-->>Web: 400 {error: "Equipment not available"}
            Web-->>Staff: แสดงข้อความ "ครุภัณฑ์ไม่ว่าง"
        end
    end

    API->>API: สร้างเลขสัญญา BRW-YYYYMM-XXX

    Note over API,DB: 🔄 Database Transaction

    API->>DB: INSERT borrowing<br/>{contractNumber, borrowerInfo, patientInfo,<br/>staffId, status: 'ACTIVE', ...}
    DB-->>API: created borrowing

    loop สร้างรายการยืมแต่ละชิ้น
        API->>DB: INSERT borrowingItem<br/>{borrowingId, equipmentId, conditionOnLend}
        API->>DB: UPDATE equipment SET status = 'BORROWED'<br/>WHERE id = equipmentId
    end

    Note over API,DB: ✅ Commit Transaction

    API-->>Web: 201 {success: true, data: borrowing}
    Web-->>Staff: แสดง toast "บันทึกสำเร็จ"<br/>Redirect ไปหน้ารายการยืม
```

### 3.2 Return Equipment (คืนครุภัณฑ์)

```mermaid
sequenceDiagram
    actor Staff as 👩‍⚕️ เจ้าหน้าที่
    participant Web as 🌐 Next.js Frontend
    participant API as ⚙️ Elysia API
    participant DB as 🐘 PostgreSQL

    Staff->>Web: เปิดรายละเอียดการยืม
    Web->>API: GET /api/borrowing/{id}<br/>Authorization: Bearer {token}
    API->>DB: SELECT borrowing WITH items, equipment
    DB-->>API: borrowing detail
    API-->>Web: 200 {data: borrowing}
    Web-->>Staff: แสดงข้อมูลการยืม + รายการครุภัณฑ์

    Staff->>Web: บันทึกสภาพครุภัณฑ์ + กด "คืน"
    Web->>API: POST /api/borrowing/{id}/return<br/>{notes, items: [{id, conditionOnReturn, returnDefectNotes}]}

    API->>API: ตรวจสอบ JWT

    Note over API,DB: 🔄 Database Transaction

    API->>DB: UPDATE borrowing<br/>SET status = 'RETURNED', returnDate = NOW()

    loop อัปเดตแต่ละรายการ
        API->>DB: UPDATE borrowingItem<br/>SET conditionOnReturn, returnDefectNotes
        API->>DB: UPDATE equipment SET status = 'AVAILABLE'<br/>WHERE id = equipmentId
    end

    Note over API,DB: ✅ Commit Transaction

    API-->>Web: 200 {success: true, message: "Returned successfully"}
    Web-->>Staff: แสดง toast "คืนครุภัณฑ์สำเร็จ"
```

### 3.3 Renew Borrowing (ต่ออายุการยืม)

```mermaid
sequenceDiagram
    actor Staff as 👩‍⚕️ เจ้าหน้าที่
    participant Web as 🌐 Next.js Frontend
    participant API as ⚙️ Elysia API
    participant DB as 🐘 PostgreSQL

    Staff->>Web: เปิดรายละเอียดการยืม + กด "ต่ออายุ"
    Web-->>Staff: แสดง dialog ให้เลือกวันที่ใหม่

    Staff->>Web: เลือกวันที่ + กด "ยืนยัน"
    Web->>API: POST /api/borrowing/{id}/renew<br/>{newDueDate: "2026-04-13", loanPeriodText: "30 วัน"}

    API->>API: ตรวจสอบ JWT
    API->>DB: UPDATE borrowing<br/>SET status = 'RENEWED',<br/>dueDate = '2026-04-13',<br/>loanPeriodText = '30 วัน'
    DB-->>API: updated borrowing

    API-->>Web: 200 {success: true, data: borrowing}
    Web-->>Staff: แสดง toast "ต่ออายุสำเร็จ"
```

---

## 4. Maintenance — ซ่อมบำรุง

### 4.1 Create Maintenance Record (บันทึกการซ่อมบำรุง)

```mermaid
sequenceDiagram
    actor Staff as 👩‍⚕️ เจ้าหน้าที่
    participant Web as 🌐 Next.js Frontend
    participant API as ⚙️ Elysia API
    participant DB as 🐘 PostgreSQL

    Staff->>Web: เปิดฟอร์ม "บันทึกซ่อมบำรุง"
    Web->>API: GET /api/equipment?limit=100<br/>Authorization: Bearer {token}
    API->>DB: SELECT equipment
    DB-->>API: equipment[]
    API-->>Web: 200 {data: {items: [...]}}
    Web-->>Staff: แสดงฟอร์ม + dropdown ครุภัณฑ์

    Staff->>Web: กรอกข้อมูล + กด "บันทึก"
    Web->>API: POST /api/maintenance<br/>{equipmentId, type: "ซ่อม",<br/>description, cost: 1500,<br/>performedAt, nextDueDate,<br/>updateStatus: "MAINTENANCE"}

    API->>API: ตรวจสอบ JWT

    Note over API,DB: 🔄 Database Transaction

    API->>DB: INSERT maintenance<br/>{equipmentId, type, description,<br/>cost, performedAt, nextDueDate, performedById}
    DB-->>API: created maintenance

    opt updateStatus ถูกระบุ
        API->>DB: UPDATE equipment<br/>SET status = 'MAINTENANCE'<br/>WHERE id = equipmentId
        DB-->>API: updated
    end

    Note over API,DB: ✅ Commit Transaction

    API-->>Web: 201 {success: true, data: maintenance}
    Web-->>Staff: แสดง toast "บันทึกสำเร็จ"<br/>Redirect ไปหน้าประวัติซ่อม
```

### 4.2 View Upcoming Maintenance (กำหนดซ่อมบำรุง)

```mermaid
sequenceDiagram
    actor Staff as 👩‍⚕️ เจ้าหน้าที่
    participant Web as 🌐 Next.js Frontend
    participant API as ⚙️ Elysia API
    participant DB as 🐘 PostgreSQL

    Staff->>Web: เปิดหน้า "กำหนดซ่อมบำรุง"
    Web->>API: GET /api/maintenance/upcoming<br/>Authorization: Bearer {token}

    API->>API: ตรวจสอบ JWT
    API->>DB: SELECT maintenance<br/>WHERE nextDueDate BETWEEN NOW() AND NOW() + 30 วัน<br/>INCLUDE equipment<br/>ORDER BY nextDueDate ASC
    DB-->>API: upcoming maintenance[]

    API-->>Web: 200 {success: true, data: [...]}
    Web-->>Staff: แสดงรายการที่ต้องซ่อมบำรุงเร็วๆนี้
```

---

## 5. User Management — จัดการผู้ใช้ (Admin Only)

### 5.1 Create User (เพิ่มผู้ใช้)

```mermaid
sequenceDiagram
    actor Admin as 👨‍💼 Admin
    participant Web as 🌐 Next.js Frontend
    participant API as ⚙️ Elysia API
    participant DB as 🐘 PostgreSQL

    Admin->>Web: เปิดฟอร์ม "เพิ่มผู้ใช้"
    Admin->>Web: กรอกข้อมูล + กด "บันทึก"
    Web->>API: POST /api/users<br/>{username, password, displayName, role: "STAFF", phone}

    API->>API: ตรวจสอบ JWT + role = ADMIN

    API->>DB: SELECT user WHERE username
    alt ชื่อผู้ใช้ซ้ำ
        DB-->>API: existing user
        API-->>Web: 400 {error: "Username already exists"}
        Web-->>Admin: แสดงข้อความ "ชื่อผู้ใช้ซ้ำ"
    end

    DB-->>API: null (ไม่ซ้ำ)
    API->>API: bcrypt.hash(password, 12 rounds)
    API->>DB: INSERT user<br/>{username, hashedPassword, displayName, role, phone}
    DB-->>API: created user

    API-->>Web: 201 {success: true, data: user}
    Web-->>Admin: แสดง toast "เพิ่มผู้ใช้สำเร็จ"<br/>Redirect ไปหน้ารายชื่อ
```

### 5.2 Update User (แก้ไขผู้ใช้)

```mermaid
sequenceDiagram
    actor Admin as 👨‍💼 Admin
    participant Web as 🌐 Next.js Frontend
    participant API as ⚙️ Elysia API
    participant DB as 🐘 PostgreSQL

    Admin->>Web: เลือกผู้ใช้ + แก้ไขข้อมูล
    Web->>API: PUT /api/users/{id}<br/>{displayName, role, phone, isBanned?, password?}

    API->>API: ตรวจสอบ JWT + role = ADMIN

    opt password ถูกระบุ
        API->>API: bcrypt.hash(newPassword, 12 rounds)
    end

    API->>DB: UPDATE user SET {fields}<br/>WHERE id
    DB-->>API: updated user

    API-->>Web: 200 {success: true, data: user}
    Web-->>Admin: แสดง toast "แก้ไขสำเร็จ"
```

---

## 6. Reports & Dashboard — รายงาน

### 6.1 Dashboard (หน้าสรุปภาพรวม)

```mermaid
sequenceDiagram
    actor User as 👤 เจ้าหน้าที่
    participant Web as 🌐 Next.js Frontend
    participant API as ⚙️ Elysia API
    participant DB as 🐘 PostgreSQL

    User->>Web: เปิดหน้า Dashboard
    Web->>API: GET /api/reports/dashboard<br/>Authorization: Bearer {token}

    API->>API: ตรวจสอบ JWT

    par ดึงข้อมูลพร้อมกัน
        API->>DB: COUNT equipment GROUP BY status
        API->>DB: COUNT borrowing WHERE status = 'ACTIVE'
        API->>DB: COUNT borrowing WHERE status = 'OVERDUE'
        API->>DB: SELECT borrowing ORDER BY createdAt DESC LIMIT 5<br/>INCLUDE items, equipment
    end

    DB-->>API: equipment stats
    DB-->>API: active count
    DB-->>API: overdue count
    DB-->>API: recent borrowings[]

    API-->>Web: 200 {data: {<br/>  equipment: {total, available, borrowed, maintenance, decommissioned},<br/>  borrowings: {active, overdue},<br/>  recentBorrowings: [...]<br/>}}

    Web-->>User: แสดงการ์ดสถิติ + กราฟ + รายการยืมล่าสุด
```

### 6.2 Export Excel (ส่งออกข้อมูล)

```mermaid
sequenceDiagram
    actor User as 👤 เจ้าหน้าที่
    participant Web as 🌐 Next.js Frontend
    participant API as ⚙️ Elysia API
    participant DB as 🐘 PostgreSQL

    User->>Web: คลิก "ส่งออก Excel"

    alt ส่งออกทะเบียนครุภัณฑ์
        Web->>API: GET /api/reports/export/equipment<br/>Authorization: Bearer {token}
        API->>DB: SELECT all equipment INCLUDE category
        DB-->>API: equipment[]
        API->>API: สร้าง Excel workbook<br/>- หัวตาราง (ภาษาไทย)<br/>- แปลงสถานะเป็นภาษาไทย<br/>- จัดรูปแบบวันที่ (th-TH)
    else ส่งออกทะเบียนยืม
        Web->>API: GET /api/reports/export/borrowing<br/>Authorization: Bearer {token}
        API->>DB: SELECT all borrowings INCLUDE items, equipment
        DB-->>API: borrowings[]
        API->>API: สร้าง Excel workbook<br/>- หัวตาราง (ภาษาไทย)<br/>- แปลงสถานะเป็นภาษาไทย
    end

    API-->>Web: 200 Excel buffer<br/>Content-Disposition: attachment
    Web-->>User: ดาวน์โหลดไฟล์ .xlsx
```

---

## 7. File Upload — อัปโหลดเอกสาร

```mermaid
sequenceDiagram
    actor Staff as 👩‍⚕️ เจ้าหน้าที่
    participant Web as 🌐 Next.js Frontend
    participant API as ⚙️ Elysia API
    participant FS as 📁 File System

    Staff->>Web: เลือกไฟล์เอกสาร
    Web->>API: POST /api/upload<br/>Content-Type: multipart/form-data<br/>Authorization: Bearer {token}

    API->>API: ตรวจสอบ JWT

    API->>API: ตรวจสอบประเภทไฟล์<br/>(JPEG, PNG, WebP, HEIC, PDF)

    alt ประเภทไม่ถูกต้อง
        API-->>Web: 400 {error: "Invalid file type"}
        Web-->>Staff: แสดงข้อความ "ประเภทไฟล์ไม่ถูกต้อง"
    end

    API->>API: ตรวจสอบขนาด ≤ 5MB

    alt ขนาดเกิน
        API-->>Web: 400 {error: "File too large"}
        Web-->>Staff: แสดงข้อความ "ไฟล์มีขนาดใหญ่เกินไป"
    end

    API->>API: สร้างชื่อไฟล์ UUID
    API->>FS: บันทึกไฟล์ไปที่ /uploads/{uuid}.ext
    FS-->>API: saved

    API-->>Web: 200 {data: {filename, url: "/uploads/...", type, size}}
    Web-->>Staff: แสดง preview ไฟล์ที่อัปโหลด
```

---

## สรุปสถาปัตยกรรมระบบ (Overview)

```mermaid
flowchart LR
    subgraph Client["🌐 Frontend (Next.js)"]
        Pages["Pages<br/>Dashboard / Equipment /<br/>Borrowing / Maintenance /<br/>Users / Reports"]
        Store["Zustand Store<br/>(Auth State)"]
        ApiClient["API Client<br/>(Auto-refresh on 401)"]
    end

    subgraph Server["⚙️ Backend (Elysia)"]
        Controllers["Controllers<br/>Auth / User / Equipment /<br/>Borrowing / Maintenance /<br/>Report / Upload"]
        Guards["Guards<br/>JWT Verify / Role Check"]
    end

    subgraph Data["💾 Data Layer"]
        DB[(PostgreSQL<br/>via Prisma)]
        Redis[(Redis<br/>Sessions / Rate Limit)]
        FS["📁 uploads/"]
    end

    Pages --> Store
    Pages --> ApiClient
    ApiClient -->|HTTP + JWT| Guards
    Guards --> Controllers
    Controllers --> DB
    Controllers --> Redis
    Controllers --> FS
```
