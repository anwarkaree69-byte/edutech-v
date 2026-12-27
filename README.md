# EduTech Portal — Vercel Deployment Package (v1.2.1)

## ไฟล์ในชุดนี้
- `index.html` — หน้าเว็บหลัก EduTech Portal (อัปเดตโหมด Guest เริ่มต้น, ซ่อนปุ่มลัด Keypad, แยก favorites ตาม user.id, Export/Import JSON Backup ครบทุกส่วน และบีบอัดรูปภาพอัตโนมัติทุกจุดอัปโหลด)
- `api/state.js` — Vercel Serverless Function สำหรับอ่าน/เขียนข้อมูลลง Postgres
- `schema.sql` — คำสั่ง SQL สร้างตาราง `portal_state`
- `package.json` — รายการ Dependencies (`@vercel/postgres`)
- `vercel.json` — การตั้งค่า SPA Rewrite บน Vercel

## ขั้นตอนการ Deploy และใช้งาน
1. แตกไฟล์ ZIP แล้วอัปโหลดไฟล์ทั้งหมดขึ้น GitHub Repository
2. เข้าสู่ระบบ Vercel → กด **Add New → Project** เลือก Repository
3. ไปที่แท็บ **Storage** เพื่อสร้างและเชื่อมต่อ **Postgres Database** (`POSTGRES_URL` จะถูกเพิ่มให้อัตโนมัติ)
4. กด **Deploy** (หรือ Redeploy หากเพิ่งเชื่อม Storage)
5. เปิดหน้าเว็บ (ระบบจะเริ่มต้นในโหมด **Guest** เสมอ) → เปิด **Access Keypad** → พิมพ์รหัสเริ่มต้น `1234` → กด **แก้ไขโปรไฟล์** เพื่อเปลี่ยนรหัส PIN Admin ทันทีหลัง Deploy
