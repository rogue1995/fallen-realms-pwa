# Google Apps Script PWA Wrapper (ทำเว็บ Apps Script ให้โหลดลงเครื่องได้)

โปรเจกต์นี้เป็น **PWA (Progressive Web App) Shell** สำหรับห่อหุ้ม **Google Apps Script Web App URL** ที่มีอยู่แล้ว เพื่อให้สามารถกด **Install App / เพิ่มลงในหน้าจอโฮม** บนมือถือ Android, iPhone/iPad (iOS) และคอมพิวเตอร์ (Chrome / Edge) ได้เหมือนแอปจริง

> **ทำไมต้องใช้ PWA Wrapper?**  
> Google Apps Script (`script.google.com`) ไม่รองรับการวางไฟล์ `manifest.json` และ Service Worker (`sw.js`) ที่ root domain โดยตรง จึงต้องมีหน้า Shell นี้ครอบไว้และโฮสต์บน HTTPS

---

## โครงสร้างไฟล์

- `config.js` — ใส่ลิงก์ Google Apps Script Web App URL และชื่อแอป
- `manifest.json` — ตั้งค่าชื่อแอป ไอคอน สีธีม และโหมดเปิดเต็มจอ (`standalone`)
- `index.html` — หน้าเว็บหลักที่ฝัง Web App พร้อมปุ่มติดตั้ง (Android/PC), คำแนะนำ (iOS), และหน้าจอรอโหลด/ออฟไลน์
- `sw.js` — Service Worker เพื่อให้เบราว์เซอร์ยอมรับเป็น PWA และเปิดติดตั้งได้
- `icons/` — ไอคอนแอปขนาด `192x192`, `512x512` และ `apple-touch-icon.png` (สามารถนำรูปของคุณมาแทนได้โดยใช้ชื่อไฟล์เดิม)
- `gas-snippet/Code.gs.example` — ตัวอย่างโค้ดที่ต้องเพิ่มใน Google Apps Script
- `start-local.bat` — ไฟล์สำหรับทดสอบรันบนเครื่อง Windows (`http://localhost:8080`)

---

## ขั้นตอนการใช้งาน

### 1. ตั้งค่าใน Google Apps Script ของคุณ
1. เปิดโปรเจกต์ Google Apps Script ของคุณ และตรวจสอบฟังก์ชัน `doGet()` ให้มี `.setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)` ตามตัวอย่างใน `gas-snippet/Code.gs.example`
2. กด **Deploy > Manage deployments** (หรือ **New deployment**) เลือกประเภท **Web app**:
   - **Execute as:** `Me` (ฉัน)
   - **Who has access:** `Anyone` (ทุกคน)
3. คัดลอก **Web app URL** (ลงท้ายด้วย `/exec`)

> **หมายเหตุ:** หากตั้งสิทธิ์แบบจำกัดเฉพาะบัญชี Google (ไม่ใช่ Anyone) เบราว์เซอร์บางตัวอาจบล็อกหน้า Login ของ Google ภายใน iframe

### 2. ใส่ลิงก์และชื่อแอปของคุณ
1. เปิดไฟล์ `config.js` แล้วแก้ค่า:
   - `GAS_WEB_APP_URL`: วางลิงก์ `/exec` ของคุณ
   - `APP_NAME`: ชื่อแอปที่ต้องการแสดง
2. เปิดไฟล์ `manifest.json` แล้วแก้ `name` และ `short_name` ให้ตรงกับชื่อแอปของคุณ
3. (ไม่บังคับ) หากต้องการเปลี่ยนไอคอน ให้แทนที่ไฟล์ PNG ในโฟลเดอร์ `icons/`

### 3. ทดสอบบนเครื่อง (Localhost)
ดับเบิลคลิกไฟล์ `start-local.bat` หรือเปิด Terminal ในโฟลเดอร์นี้แล้วรัน:
```powershell
python -m http.server 8080
```
จากนั้นเปิด `http://localhost:8080` ใน Chrome หรือ Edge (เบราว์เซอร์จะให้สิทธิ์ทดสอบ PWA บน `localhost` ได้ทันที และจะมีไอคอน **ติดตั้งแอป** ที่แถบ Address Bar)

### 4. นำขึ้นโฮสต์ HTTPS ฟรี (เพื่อใช้ติดตั้งบนมือถือ)
PWA **ต้องทำงานผ่าน HTTPS** มือถือจึงจะขึ้นปุ่มติดตั้ง แนะนำบริการฟรีที่อัปโหลดโฟลเดอร์นี้ได้ทันที:
- **Netlify Drop:** ลากทั้งโฟลเดอร์ `gas-pwa-wrapper` ไปวางบนหน้าเว็บ Netlify Drop ก็จะได้ลิงก์ `https://...` ทันที
- **Cloudflare Pages** หรือ **GitHub Pages** หรือ **Vercel**

### 5. วิธีโหลดลงเครื่อง
- **Android (Chrome):** เปิดลิงก์ HTTPS -> กดปุ่ม **"ติดตั้ง"** ที่เด้งขึ้นมา หรือกดเมนู `⋮` -> **Install app / เพิ่มลงในหน้าจอหลัก**
- **iPhone / iPad (Safari):** เปิดลิงก์ HTTPS -> แตะปุ่ม **แชร์ (Share)** -> เลือก **เพิ่มไปยังหน้าจอโฮม (Add to Home Screen)**
- **Windows / Mac (Chrome / Edge):** กดไอคอนรูปหน้าจอ/เครื่องหมาย `+` ที่แถบ Address Bar -> **Install**
