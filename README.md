# Body, Clothes & Health — Games 081–090

ชุดเกม HTML แบบไฟล์เดียวจำนวน 10 เกม แต่ละเกมมีเมนูเต็ม Teacher Menu, Settings, 10/15/20 questions, Speech Synthesis, Web Speech fallback, MediaPipe Hands camera mode และ Mouse/Touch fallback.

## เปิดใช้งาน

1. เปิด Terminal ในโฟลเดอร์นี้
2. รัน `python -m http.server 8000`
3. เปิด `http://localhost:8000/index.html`
4. มือถือเครื่องอื่นต้องใช้ HTTPS หรือ deploy บนบริการ static hosting

## หมายเหตุ

- Camera Hand ใช้ MediaPipe Hands จาก CDN จึงต้องเชื่อมต่ออินเทอร์เน็ตครั้งแรก
- Speech Recognition รองรับดีที่สุดบน Chrome/Edge; หากไม่รองรับ เกมเสียงมีปุ่มยืนยันสำรอง
- ข้อมูลครูและความคืบหน้าบันทึกใน localStorage แยกแต่ละเกม
- แก้รายการคำศัพท์ได้ที่ Teacher Menu รูปแบบ `word|ไทย|category|emoji|sentence`
