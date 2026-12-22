# Looker Studio Daily Command Center

เว็บ Command Center สำหรับติดตามตารางปฏิบัติการบินและธุรการฝูง 501 โดยแสดงวันและเวลาประเทศไทย (Asia/Bangkok) พร้อมเลือกช่วงข้อมูลย้อนหลังและฝังรายงาน Looker Studio

## เปิดใช้งานผ่าน GitHub Pages

1. เข้า Repository → **Settings**
2. เลือก **Pages** ในแถบเมนูด้านซ้าย
3. ในหัวข้อ **Build and deployment** เลือก **Deploy from a branch**
4. เลือก branch `main` และ folder `/ (root)) แล้วกด **Save**
5. รอ GitHub สร้างเว็บไซต์ แล้วเปิด URL ที่แสดงในหน้า Pages (โดยทั่วไปคือ `https://firerescuewing5.github.io/looker-studio-daily-command-center/`)

ไฟล์ `index.html` ที่ราก Repository จะโหลดแพ็กเกจ ZIP และเปิดหน้าแดชบอร์ดเดิมในเบราว์เซอร์ Chrome รุ่นปัจจุบันโดยอัตโนมัติ

## การตั้งค่า Looker Studio

หากรายงานไม่แสดงใน iframe ให้เจ้าของรายงานเปิด **File → Embed report → Enable embedding** และกำหนดสิทธิ์การแชร์ให้เหมาะสมกับผู้ใช้งาน

เว็บจะส่งพารามิเตอร์ช่วงวันที่ในรูปแบบ `YYYYMMDD` ไปยัง Looker Studio ตามค่าที่ตั้งไว้ในหน้าเว็บ

## ไฟล์ใน Repository

- `index.html` หน้าเริ่มต้นสำหรับ GitHub Pages และตัวโหลดแดชบอร์ด
- `looker_studio_daily_command_center_github.zip` แพ็กเกจต้นฉบับ ซึ่งมี `index.html` และคู่มือ

## ดาวน์โหลดแพ็กเกจ

[ดาวน์โหลด ZIP](./looker_studio_daily_command_center_github.zip)
