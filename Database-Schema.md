# DB:USER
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
role| enum(...)

# DB:FIELD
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

 