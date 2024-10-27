### Register an user

`POST /api/register`

Allow to register an user to the app.

* Registration using an existent _username_ is not allowed
* Registration using an existent _email_ is not allowed
* With the registration an user receives automatically the `customer` role. It is possible to enable the `admin` role manually on the db to perform admin operations.

Request params:

| param | type | mandatory |
| --- | --- | --- |
| username | string | yes |
| password | string | yes |
| email | string | yes | 

Example of input body:

```json
{
    "username": "customer",
    "password": "qwe123",
    "email": "test@456.it"
}
```

If the registration is successfully, it returns the http status code 200.
Otherwise it returns one of the following http status code:

| http code  | reason | 
| --- | --- | 
| 400 | If validation of input data fails | 
| 500 | If registration fails and for others errors |

***
### Login

`POST /api/login`

Allow to login into the app. 
It returns a token to use to call the others APIs

| param | type | mandatory |
| --- | --- | --- | 
| username | string | yes |
| password | string | yes |

Example of input body:

```json
{
    "username": "customer",
    "password": "qwe123"
}
```

If the login is successfully, it returns the http status code 200 and the token in the response.

Response params:

| param  | type | mandatory |
| --- | --- | --- | 
| token | string | yes |

For example:

```json
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZFVzZXIiOjIsInJvbGUiOiJjdXN0b21lciIsImlhdCI6MTczMDA1OTIwOSwiZXhwIjoxNzMwMDYyODA5fQ.HzunXt3SNNTks1ZNYx35D5g6z_RQ8Kn9goZyLm9HK-k"
}
```

If the login fails, it returns one of the following http status code:

| http code  | reason | 
| --- | --- | 
| 400 | If validation of input data fails | 
| 500 | If login fails and for others errors | 
