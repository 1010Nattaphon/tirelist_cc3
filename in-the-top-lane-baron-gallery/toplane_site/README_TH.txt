IN THE TOP LANE — วิธีเผยแพร่เว็บไซต์ด้วย GitHub Pages

1) สมัคร/เข้าสู่ระบบ GitHub: https://github.com
2) กด New repository
3) ตั้งชื่อ repository เช่น in-the-top-lane
4) เลือก Public แล้วกด Create repository
5) กด Add file > Upload files
6) อัปโหลดไฟล์ index.html จากโฟลเดอร์นี้
7) กด Commit changes
8) เข้า Settings > Pages
9) ใน Build and deployment เลือก Deploy from a branch
10) เลือก Branch: main และ Folder: /(root) แล้วกด Save
11) รอสักครู่ แล้วเปิด URL ที่ GitHub Pages แสดง (รูปแบบ https://ชื่อผู้ใช้.github.io/in-the-top-lane/)

หมายเหตุสำคัญ:
- ไฟล์นี้เป็นเว็บไซต์แบบ Static ไม่ต้องมีเซิร์ฟเวอร์หลังบ้าน
- ผู้ใช้แต่ละคนจะบันทึก Tier List ไว้ใน localStorage ของเบราว์เซอร์/อุปกรณ์ตัวเอง
- การเปิดลิงก์เดียวกันไม่ได้ทำให้เห็นหรือแก้ไข Tier List ของคนอื่นร่วมกัน
- หากต้องการระบบบัญชีผู้ใช้/บันทึกบนคลาวด์/แชร์ Tier List ให้คนอื่นแก้ไข ต้องเพิ่มฐานข้อมูลและระบบ Backend ในขั้นต่อไป
