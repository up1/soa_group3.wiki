# **Authentication**
## /auth
```json
{
    "email": "example@footballsystem.com",
    "password": "thisispassword"
}
```
## /auth/regis
```json
{
    "email": "example@footballsystem.com",
    "password": "thisispassword",
    "name": "Prayuth Chan-O-Cha",
    "user_name": "prayuth",
    "profile_picture": "path/to/picture",
    "type": "customer",
}
```

```json
{
    "email": "example@footballsystem.com",
    "password": "thisispassword",
    "name": "Prayuth Chan-O-Cha",
    "user_name": "ArmyStadium",
    "stadium_name": "Army Stadium",
    "area": "Lat Krabang",
    "city": "Bangkok",
    "open_time": "08:00",
    "close_time": "00:00",
    "profile_picture": "path/to/picture",
    "type": "manager",
}
```

# **User**
## /user/{ID}
```json
{
    "id": "1",
    "user_name": "ArmyStadium",
    "fullname": "Prayuth Chan-O-Cha",
    "email": "example@footballsystem.com",
    "profile_picture": "path/to/picture",
    "user_type": "manager"
}
```

# **Reservation**
## /reserve/{ID}
```json
[
    {
        "id": "1",
        "stadium_name": "Army Stadium",
        "field_name": "Army Stadium 1",
        "field_no": "5",
        "date": "30-02-2017",
        "start_time": "18:00",
        "end_time": "20:00"
    },
    {
        "id": "2",
        "stadium_name": "Burirum Stadium",
        "field_name": "Burirum Stadium 4",
        "field_no": "14",
        "date": "05-03-2017",
        "start_time": "17:00",
        "end_time": "22:00"
    }
]
```
## /reserve/{FieldNo}/{ID}
```json
{
    "id": "1",
    "field_no": "5",
    "stadium_name": "Army Stadium",
    "field_name": "Army Stadium 1",
    "date": "30-02-2017",
    "start_time": "18:00",
    "end_time": "20:00"
}
```

# **Management**
## /manage/create and /manage/edit
```json
{
    "field_no": "5",
    "stadium_name": "Army Stadium",
    "field_name": "Army Stadium 1",
    "size": "medium",
}
```
## /manage/reserve
```json
{
    "id": "1",
    "stadium_name": "Army Stadium",
    "field_name": "Army Stadium 1",
    "field_no": "5",
    "date": "30-02-2017",
    "start_time": "18:00",
    "end_time": "20:00",
    "status": "Confirm|Decline"
}
```
## /manage/news
```json
{
    "id": "1",
    "user_name": "ArmyStadium",
    "stadium_name": "Army Stadium",
    "profile_picture": "path/to/picture",
    "cover_pic": "path/to/picture",
    "description": "details",
}
```

# **Admin**
## /admin/{ID}
```json
{
    "id": "1",
    "user_name": "ArmyStadium",
    "stadium_name": "Army Stadium",
    "admin_name": "Prayuth Chan-O-Cha",
    "email": "example@footballsystem.com",
    "profile_picture": "path/to/picture",
}
```