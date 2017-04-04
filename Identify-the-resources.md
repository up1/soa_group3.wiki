# Authentication
### /auth
Resource|Method|Description
--- | --- | ---
/auth| post | login ด้วย idและ password

### /auth/regis
Resource|Method|Description
--- | --- | ---
/auth/regis| post | สร้างuserในฐานข้อมูล

# User
### /user
Resource|Method|Description
--- | --- | ---
/user/{ID}| get | getข้อมูลuserจากid
/user| put | แก้ไขข้อมูลuserที่กำลังใช้งาน

# Reservation
### /reserv
Resource|Method|Description
--- | --- | ---
/reserv | get | listของสนาม
/reserv/{ID}| get | listของสนามที่userจอง
/reserv/{ID}/history| get | listของสนามที่userเคยจอง
/reserv/{FieldNo}/{ID}| post | สร้างการจองสนาม 
/reserv/{FieldNo}/{ID}| put | แก้ไขการจองสนาม
/reserv/{FieldNo}/{ID}| delete | ลบการจองสนาม

#Management
### /manage/create
Resource|Method|Description
--- | --- | ---
/manage/create| post | สร้างสนามที่สามารถจองได้

### /manage/edit
Resource|Method|Description
--- | --- | ---
/manage/edit| put | แก้ไขข้อมูลสนาม
/manage/edit| delete | ลบสนาม


### /manage/reserve
Resource|Method|Description
--- | --- | ---
/manage/reserve|put|อัพเดทสถานะการจองของ
/manage/reserve|delete|ยกเลิกการจอง

### /manage/news
Resource|Method|Description
--- | --- | ---
/manage/news|put|แก้ไขป้ายประกาศ
/manage/news|post|สร้างป้ายประกาศ
/manage/news|delete|ลบป้ายประกาศ

#Admin
### /admin
Resource|Method|Description
--- | --- | ---
/admin/{ID}| get | get listข้อมูลadmin
/admin/{ID}| put | แก้ไขข้อมูล admin
