# Login
![](https://github.com/up1/soa_group3/blob/master/image/admin_blueprint/1_admin_Login.jpg)

* ## login api

```GET /user```

Request

```javascript
{
    "username": "admin"
    "password": "admin"
}
```

Response

```javascript
{
  "id": 1,
  "fullname": "TestUser",
  "email": "user@test.com",
  "address": "address1",
  "picture": "Tc/f/d/s",
  "username": "admin",
  "password": "admin",
  "role": "admin"
}
```

# Manage User
![](https://github.com/up1/soa_group3/blob/master/image/admin_blueprint/admin_delete_user.jpg)

* ## list-of-user api

```GET /users```

Request
```javascript
{}
````
Response

```javascript
[
  {
    "id": 1,
    "fullname": "TestUser",
    "email": "user@test.com",
    "address": "address1",
    "picture": "Tc/f/d/s",
    "username": "username",
    "password": "username",
    "role": "user"
  },
  {
    "id": 2,
    "fullname": "TestManager",
    "email": "manager@test.com",
    "address": "address2",
    "picture": "Tc/f/d/s",
    "username": "manager",
    "password": "manager",
    "role": "manager"
  },
  {
    "id": 3,
    "fullname": "TestAdmin",
    "email": "admin@test.com",
    "address": "address3",
    "picture": "Tc/f/d/s",
    "username": "admin",
    "password": "admin",
    "role": "admin"
  },
  {
    "id": 4,
    "fullname": "TestUser2",
    "email": "user2@test.com",
    "address": "address4",
    "picture": "Tc/f/d/s",
    "username": "username2",
    "password": "username",
    "role": "user"
  },
  {
    "id": 5,
    "fullname": "TestUser3",
    "email": "user3@test.com",
    "address": "address5",
    "picture": "Tc/f/d/s",
    "username": "username3",
    "password": "username",
    "role": "user"
  }
]
```

* ## delete-user api

```delete /user/{id}/delete```

Request

```javascript
{
    "user_id":1
}
```

Response : status 200 OK

```javascript
{
}
```

# Manage Field
![](https://github.com/up1/soa_group3/blob/master/image/admin_blueprint/3_admin_delete_field.jpg)

* ## list-of-field api

```GET /listfield```

Request
```javascript
{}
````
Response

```javascript
[
  {
    "field_id": 1,
    "field_name": "SamPaoSan Football",
    "tel": "081-732-7343",
    "price": "3,000 - 3,500",
    "location": "98/1 M.13 Soi.Kubon Ramintra road ",
    "email": "sampaosan@hotmail.com",
    "website": null,
    "detail": "Test123",
    "image": "path to image",
    "stime": 9,
    "etime": 24,
    "username": "man"
    },
  {
    "field_id": 2,
    "field_name": "KaoSan Football",
    "tel": "081-918-2677",
    "price": "2,000 - 2,600",
    "location": "Suansiam Soi 16 Bangkok 10320",
    "email": "aphone2501@yahoo.com",
    "website": null,
    "detail": null,
    "image": "path to image",
    "stime": 9,
    "etime": 24,
    "username": "man1"
  },
    {
    "field_id": 3,
    "field_name": "TungTraKai Football",
    "tel": "02-513-3425",
    "price": "1,200 - 1,300",
    "location": "Soi Ladprao 18 Ladprao road Bangkok 10900",
    "email": null,
    "website": null,
    "detail": null,
    "image": "path to image",
    "stime": 9,
    "etime": 24,
    "username": "man2"
  }
]
```

* ## delete-field api

```delete /field/{field_id}/delete```

Request

```javascript
{
    "field_id":1
}
```

Response : status 200 OK

```javascript
{
}
```

