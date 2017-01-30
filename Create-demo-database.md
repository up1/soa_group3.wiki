## ขั้นตอนการสร้าง ฐานข้อมูล demo สำหรับ user-service ด้วย cmd

- เข้า mysql ผ่าน cmd (username = root, password = root/123456 *ถ้ามีการเปลี่ยนแปลงให้เปลี่ยนในตัวโค้ด (\user-service\src\main\resources\application.properties) ด้วย)
- เมื่อเข้า mysql ได้แล้ว ให้พิมพ์ "show databases;" เพื่อตรวจสอบว่ามีฐาน ข้อมูล ที่ชื่อ demo อยู่ไหม

> กรณีที่ไม่มี ฐานข้อมูล demo ให้ทำการ สร้างโดยพิมพ์ "CREATE DATABASE demo;"

- พิมพ์ "use demo;" เพื่อทำการใช้ฐานข้อมูล demo
- พิมพ์ "show tables;" เพื่อดูว่า มีฐานข้อมูล users อยู่รึเปล่า

> กรณีที่มีให้พิมพ์ "desc users;" เพื่อดูโครงสร้างของ table

>- ถ้าไม่มี column (id,fistname,lastname) 
>- * พิมพ์ "drop table users;" แล้วไป *กรณีไม่มีฐานข้อมูล users*

>- * หรือ "ALTER TABLE users ADD COLUMN (id int(11), firstname varchar(20), lastname varchar(20));"

> กรณีไม่มีฐานข้อมูล users
>- พิมพ์ "CREATE TABLE users (id int(11), firstname varchar(20), lastname varchar(20));"

- ทำการเพิ่มข้อมูลลงในฐานข้อมูล

>  insert into users values(1,'aa','bb');
>  insert into users values(2,'aa','bb');
>  insert into users values(3,'aa','bb');
>  insert into users values(4,'aa','bb');
>  insert into users values(5,'aa','bb');
>  insert into users values(6,'aa','bb');


*** เสร็จสิ้นการเตรียมฐานข้อมูลสำหรับ user-service ***