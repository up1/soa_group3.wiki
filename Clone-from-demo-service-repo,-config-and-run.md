## ขั้นตอนการติดตั้งและตั้งค่า user-service

[ขั้นตอนการเตรียมฐานข้อมูล demo](Create demo database)

1. Clone Project จาก Repository "demo-service" ด้วยคำสั่ง

    `git clone https://github.com/up1/demo-service.git`

2. เมื่อ Clone เสร็จแล้วให้ไปโฟลเดอร์ `demo-service/user-service/src/main/resources/` จะเจอไฟล์ `application.properties` ให้ทำการเปิดด้วย Text Editor อะไรก็ได้ที่ไม่ใช่ MS Word (เช่น Notepad, Sublime, Atom, VS Code) 


3. เมื่อเปิดแล้วให้ทำการแก้ไข URL , User และ Password ของ Database ให้ตรงกับที่เราใช้งานโดยแก้ในส่วนต่างๆ ดังนี้

    ### URL

    `datasource.url=jdbc:mysql://localhost:3306/demo`

    localhost = ชื่อ hostname ของ Database (ถ้าใช้เครื่องตัวเองเป็น Database Server ก็ไม่ต้องยุ่งกับมัน)

    3306 = port ของ Database (3306 คือ Default Port ของ MySQL)

    demo = ชื่อของ Database ที่เราต้องการเชื่อมต่อ

    ### Username & Password

    `datasource.username=root`

    root ให้แทนด้วยชื่อ User ที่ใช้ในการเข้าถึงฐานข้อมูล

    `datasource.password=123456`

    123456 ให้แทนด้วยชื่อ Password ที่ใช้ในการเข้าถึงฐานข้อมูล

4. ต่อไปเป็นขั้นตอนในส่วนของการรันตัว user-service ให้ทำการพิมพ์ไปยัง directory ของ 'demo-service/user-service/'

5. ใช้คำสั่ง `mvn clean package` เพื่อทำการ Build Project

6. ไฟล์ที่ได้จากการ Build จะอยู่ที่ `Directory target/`

7. ใช้คำสั่ง `java -jar ./target/user-service.jar` เพื่อรันตัวระบบขึ้นมา

8. เปิดเว็บบราวเซอร์ไปที่ URL 'http://localhost:9001/users' (ค่าเริ่มต้น page=1, item_per_page=10)

9. ทำการเปลี่ยนพารามิเตอร์ page,item_per_page ที่ URL เช่น 'http://localhost:9001/users?page=2&item_per_page=5'