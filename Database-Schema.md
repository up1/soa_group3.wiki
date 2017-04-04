# DB:USER
![](https://cloud.githubusercontent.com/assets/25024345/24621405/8c7a72aa-18cb-11e7-9c2f-f6ff7ede80b1.PNG)
##  Table:USERS
Field | Type
--- | ---
**user_id** | int(11)
user_fullname| varchar(100)
user_email|varchar(100)
user_address| varchar(200)
user_picture| varchar(100)
username| varchar(100)
password| varchar(100)
role| enum('user','manager','admin')

# DB:FIELD
![](https://cloud.githubusercontent.com/assets/25024345/24621409/8fc55a56-18cb-11e7-8c39-83f3514ad8a0.PNG)
## Table:FIELD
Field | Type
--- | ---
**field_id** | int(11)
field_name| varchar(300)
tel| varchar(200)
price_range| varchar(45)
location| varchar(500)
email| varchar(45)
website| varchar(45)
detail| varchar(400)
image| varchar(400)
start_time| datetime
end_time| datetime
username| varchar(100)
## Table:FIELD_EXTEND
Field | Type
--- | ---
**ex_id** | int(11)
field_id| int(11)
fieldex_name| varchar(45)
rent| int(11)
image| varchar(400)
size| varchar(45)
floor| varchar(45)
# DB:RESERV
![](https://cloud.githubusercontent.com/assets/25024345/24621416/94bc263e-18cb-11e7-8fe0-932269579ed0.PNG)
## Table:RESERV
Field | Type
--- | ---
reserv_id | int(11)
reserv_user| varchar(100)
reserv_field_id| int(11)
reserv_ex_id| int(11)
reserv_time| int(11)
reserv_date| date
reserv_status| varchar(45)

# File Storage:Picture
Field | Type
--- | ---
Picture | Path

 