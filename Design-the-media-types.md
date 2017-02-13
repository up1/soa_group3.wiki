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
        "date": "30-02-2017",
        "start_time": "18:00",
        "end_time": "20:00",
    },
    {
        "id": "2",
        "stadium_name": "Burirum Stadium",
        "date": "05-03-2017",
        "start_time": "17:00",
        "end_time": "22:00",
    }
]
```