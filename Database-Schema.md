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
**field_id** | int
field_name| varchar
tel| varchar
price_range| varchar
location| varchar
email| varchar
website| varchar
detail| varchar
image| varchar
start_time| datetime
end_time| datetime
username| varchar
## Table:FIELD_EXTEND
Field | Type
--- | ---
**ex_id** | int
field_id| int
fieldex_name| varchar
rent| int
image| varchar
size| varchar
floor| varchar
# DB:RESERV
## Table:RESERV
Field | Type
--- | ---
reserv_id | int
reserv_user| varchar
reserv_field_id| int
reserv_ex_id| int
reserv_time| int
reserv_date| date
reserv_status| varchar

# File Storage:Picture
Field | Type
--- | ---
Picture | Path

 