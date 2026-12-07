# Removefootprint Guides - GitHub Pages

เว็บความรู้แยกจากเว็บหลัก เนื้อหาเน้นความเป็นส่วนตัว การตรวจสอบข้อมูล และแนวทางขอแก้ไขอย่างรับผิดชอบ

## ตั้งค่า URL ก่อน deploy

แทนที่ yokminasai ในไฟล์ HTML, robots.txt และ sitemap.xml ด้วย GitHub username จริง

## Deploy

สร้าง repository ชื่อ removefootprint-guides แล้วอัปโหลดไฟล์ในโฟลเดอร์นี้ไปที่ root ของ repository จากนั้นเปิด Settings -> Pages -> Deploy from a branch -> main -> /(root)

หลังเว็บขึ้นแล้ว ให้เพิ่ม property URL ใน Google Search Console และส่ง /sitemap.xml
