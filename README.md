# Looker Studio Daily Command Center

เว็บ Command Center สำหรับติดตามตารางปฏิบัติการบินและธุรการฝูง 501 โดยแสดงวันและเวลาประเทศไทย (Asia/Bangkok) พร้อมเลือกช่วงข้อมูลย้อนหลังและฝังรายงาน Looker Studio

## GitHub Pages

1. เปิด Settings → Pages
2. ใน Build and deployment เลือก Deploy from a branch
3. เลือก branch `main` และ folder `/ (root)` แล้วกด Save
4. เปิด URL ที่ GitHub Pages แสดงหลังเผยแพร่

## การตั้งค่า Looker Studio

หากรายงานไม่แสดงใน iframe ให้เจ้าของรายงานเปิด File → Embed report → Enable embedding และกำหนดสิทธิ์การแชร์ให้เหมาะสมกับผู้ใช้งาน

เว็บจะส่งพารามิเตอร์ช่วงวันที่ในรูปแบบ `YYYYMMDD` ไปยัง Looker Studio ตามค่าที่ตั้งไว้ในหน้าเว็บ

## ไฟล์หลัก

- `index.html` เว็บ Command Center
