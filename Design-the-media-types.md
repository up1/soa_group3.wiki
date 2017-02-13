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
    "user_name": "ArmyStadium",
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
    "name": "Prayuth Chan-O-Cha",
    "email": "example@footballsystem.com",
    "profile_picture": "path/to/picture",
    "type": "manager"
}
```

# **Reservation**
## /reserve/{ID}
```json
[
    {
        "id": "1",
        "stadium_name": "Army Stadium",
        "field_no": "5",
        "date": "30-02-2017",
        "start_time": "18:00",
        "end_time": "20:00",
    },
    {
        "id": "2",
        "stadium_name": "Burirum Stadium",
        "field_no": "14",
        "date": "05-03-2017",
        "start_time": "17:00",
        "end_time": "22:00",
    }
]
```
## /reserve/{FieldNo}/{ID}
```json
{
    "field_no": "5",
    "stadium_name": "Army Stadium",
    "id": "1",
    "date": "30-02-2017",
    "start_time": "18:00",
    "end_time": "20:00",
}
```
