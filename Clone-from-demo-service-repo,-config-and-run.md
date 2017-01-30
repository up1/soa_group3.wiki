## ขั้นตอนการติดตั้งและตั้งค่า user-service

1. Clone Project จาก Repository "demo-service" ด้วยคำสั่ง

    `git clone https://github.com/up1/demo-service.git`

2. เมื่อ Clone เสร็จแล้วให้ไปโฟลเดอร์ `demo-service/user-service/src/main/resources/` จะเจอไฟล์ `application.properties` ให้ทำการเปิดด้วย Text Editor อะไรก็ได้ที่ไม่ใช่ MS Word (เช่น Notepad, Sublime, Atom, VS Code) 


3. เมื่อเปิดแล้วให้ทำการแก้ไข URL , User และ Password ของ Database โดยแก้ในส่วนต่างๆ ดังนี้

    `datasource.url=jdbc:mysql://localhost:3306/demo`

    localhost = ชื่อ hostname ของ Database (ถ้าใช้เครื่องตัวเองเป็น Database Server ก็ไม่ต้องยุ่งกับมัน)

    3306 = port ของ Database (3306 คือ Default Port ของ MySQL)

    demo = ชื่อของ Database ที่เราต้องการเชื่อมต่อ