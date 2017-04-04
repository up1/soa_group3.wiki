# Register and Login
![](https://github.com/up1/soa_group3/blob/master/image/manager_blueprint/1_Manager_Register_Login.jpg)

* ## register api

```POST /user/add```

Request

```javascript
{
    "username":"tester",
    "user_fullname":"test case",
    "user_email":"Test@mail",
    "user_address":"test 20001",
    "user_picture":"path to image",
    "password":"aVcde",
    "user_role":"manager"
}
```


Response: status 201 Created

```javascript
{}
```

* ## login api

```GET /user```

Request

```javascript
{
    "username": "manager"
    "password": "manager"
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
  "username": "manager",
  "password": "manager",
  "role": "manager"
}
```

# Add Field
![](https://github.com/up1/soa_group3/blob/master/image/manager_blueprint/2_Manager_add_field.jpg)

* ## add-subfield api
```POST /manager/add```

Request

```javascript
{
    "fieldex_name":"Teset"
    "rent":500
    "image":"path to image"
    "size":"50x150"
    "floor":"Natural grass"
}
```


Response: status 201 Created

```javascript
{}
```


# Edit Field
![](https://github.com/up1/soa_group3/blob/master/image/manager_blueprint/3_Manager_edit_field.jpg)

* ## edit-subfield api
```POST /manager/{ex_id}/update```

Request

```javascript
{
    "ex_id":1
    "fieldex_name":"Teset"
    "rent":500
    "image":"path to image"
    "size":"50x150"
    "floor":"Natural grass"
}
```


Response: status 200 OK

```javascript
{}
```

# Confirm Booking
![](https://github.com/up1/soa_group3/blob/master/image/manager_blueprint/4_Manager_confirm_book.jpg)

* ## list-of-reserve api

```GET /reserv```

Request
```javascript
{ 
    "reserv_field_id": 1
}
````
Response

```javascript
[
  {
    "reserv_id": 1,
    "reserv_user": "TestUser",
    "reserv_field_id": 1,
    "reserv_ex_id": 1,
    "reserv_time": 1,
    "reserv_date": "2017-03-12",
    "reserv_status": "pending"
  },
  {
    "reserv_id": 2,
    "reserv_user": "TestUser",
    "reserv_field_id": 1,
    "reserv_ex_id": 1,
    "reserv_time": 2,
    "reserv_date": "2017-03-12",
    "reserv_status": "pending"
  },
  {
    "reserv_id": 3,
    "reserv_user": "TestUser",
    "reserv_field_id": 1,
    "reserv_ex_id": 1,
    "reserv_time": 3,
    "reserv_date": "2017-03-12",
    "reserv_status": "pending"
  },
  {
    "reserv_id": 4,
    "reserv_user": "TestUser",
    "reserv_field_id": 1,
    "reserv_ex_id": 1,
    "reserv_time": 4,
    "reserv_date": "2017-03-12",
    "reserv_status": "pending"
  }
]
```

* ## confirm-reserve api

```put /reserv/{reserv_id}/confirm```

Request

```javascript
{
    "reserv_id": 21
}
```

Response : status 200 OK

```javascript
{
}
```


# Cancel Booking
![](https://github.com/up1/soa_group3/blob/master/image/manager_blueprint/5_Manager_cancel_book.jpg)

* ## list-of-reserve api

```GET /reserv```

Request
```javascript
{ 
    "reserv_field_id": 1
}
````
Response

```javascript
[
  {
    "reserv_id": 1,
    "reserv_user": "TestUser",
    "reserv_field_id": 1,
    "reserv_ex_id": 1,
    "reserv_time": 1,
    "reserv_date": "2017-03-12",
    "reserv_status": "pending"
  },
  {
    "reserv_id": 2,
    "reserv_user": "TestUser",
    "reserv_field_id": 1,
    "reserv_ex_id": 1,
    "reserv_time": 2,
    "reserv_date": "2017-03-12",
    "reserv_status": "pending"
  },
  {
    "reserv_id": 3,
    "reserv_user": "TestUser",
    "reserv_field_id": 1,
    "reserv_ex_id": 1,
    "reserv_time": 3,
    "reserv_date": "2017-03-12",
    "reserv_status": "pending"
  },
  {
    "reserv_id": 4,
    "reserv_user": "TestUser",
    "reserv_field_id": 1,
    "reserv_ex_id": 1,
    "reserv_time": 4,
    "reserv_date": "2017-03-12",
    "reserv_status": "pending"
  }
]
```

* ## confirm-reserve api

```put /reserv/{reserv_id}/confirm```

Request

```javascript
{
    "reserv_id": 21
}
```

Response : status 200 OK

```javascript
{
}
```


* ## cancel-reserve api

```put /reserv/{reserv_id}/cancel```

Request

```javascript
{
    "reserv_id": 21
}
```

Response : status 200 OK

```javascript
{
}
```

# Manage Account
![](https://github.com/up1/soa_group3/blob/master/image/manager_blueprint/Manager_manage.jpg)


* ## user-detail api

```GET /user/{id}```

Request

```javascript
{
    "id": 1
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
  "username": "manager",
  "password": "manager",
  "role": "manager"
}
```

* ## update-profile api

```put /user/{id}/update```

Request

```javascript

{
    "user_id"=1,
    "user_fullname":"test case",
    "user_email":"Test@mail",
    "user_address":"test 20001",
    "user_picture":"C:\image",
    "password":"teeeAe123"
}
```

Response : status 200 OK

```javascript
{
}
```

# View History
![](https://github.com/up1/soa_group3/blob/master/image/manager_blueprint/Manager_history.jpg)

* ## list-of-reserve api

```GET /reserv```

Request
```javascript
{ 
    "reserv_ex_id": 1
}
````
Response

```javascript
[
  {
    "reserv_id": 1,
    "reserv_user": "TestUser",
    "reserv_field_id": 1,
    "reserv_ex_id": 1,
    "reserv_time": 1,
    "reserv_date": "2017-03-12",
    "reserv_status": "pending"
  },
  {
    "reserv_id": 2,
    "reserv_user": "TestUser",
    "reserv_field_id": 1,
    "reserv_ex_id": 1,
    "reserv_time": 2,
    "reserv_date": "2017-03-12",
    "reserv_status": "pending"
  },
  {
    "reserv_id": 3,
    "reserv_user": "TestUser",
    "reserv_field_id": 1,
    "reserv_ex_id": 1,
    "reserv_time": 3,
    "reserv_date": "2017-03-12",
    "reserv_status": "pending"
  },
  {
    "reserv_id": 4,
    "reserv_user": "TestUser",
    "reserv_field_id": 1,
    "reserv_ex_id": 1,
    "reserv_time": 4,
    "reserv_date": "2017-03-12",
    "reserv_status": "pending"
  }
]
```