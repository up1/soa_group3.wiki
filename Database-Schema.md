# DB:USER
##  Table:USERS
Field | Type
--- | ---
**user_id** | int
username| varchar
password| varchar
role| varcher

## Table:PROFILE
Field | Type
--- | ---
**user_id** | int
user_fullname| varchar
user_address| varchar
user_picture| BLOB
user_email|varchar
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
img| BLOB
start_time| int
end_time| int
username| varchar
## Table:FIELD_EXTEND
Field | Type
--- | ---
**ex_id** | int
field_id| int
fieldex_name| varchar
rent| int
img| BLOB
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
reserv_date| varchar
reserv_status| varchar



 