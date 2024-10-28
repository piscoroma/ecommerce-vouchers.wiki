### Update user

`PUT /api/user`

Allow to update user data.

* Callable only from logged user

| param | type | mandatory | where |
| --- | --- | --- | --- |
| password | string | no | body |
| name | string | no | body |
| surname | string | no | body |
| phone | string | no | body |
| address | string | no | body |
| Authorization | string | yes | header |

Example of input body:

```json
{
    "name": "Mario",
    "surname": "Rossi",
    "phone": "3457645789",
    "address": "Via del mare 3 Torino TO 10144"
}
```
If the user has been updated successfully, it returns the http status code 200.
Otherwise, it returns one of the following http status code:

| http code  | reason | 
| --- | --- | 
| 400 | If validation of input data fails |
| 401 | If the user is unauthorized |
| 500 | If update fails and for others errors |

***
### Get user

`GET /api/user/:id`

Allow to retrieve an user

* Callable only from logged user
* User with `customer` role can retrieve only his user
* User with `admin` role can retrieve any user

Request does not require input body.

| param | type | mandatory | where |
| --- | --- | --- | --- |
| Authorization | string | yes | header |

It returns the http status code 200 and the user in the response.

Response params:

| param  | type | mandatory |
| --- | --- | --- | 
| username | string | yes |
| email | string | yes |
| role | string | yes |
| surname | string | yes |
| phone | string | yes |
| address | string | yes |
| createdAt | string | yes |
| updatedAt | string | yes |

For example:

```json
{
    "username": "customer",
    "email": "test@456.it",
    "role": "customer",
    "surname": "Rossi",
    "phone": "3403567845",
    "address": "Via Caspio 3",
    "createdAt": "2024-10-27T12:21:20.685Z",
    "updatedAt": "2024-10-27T14:33:04.754Z"
}
```

If the request fails, it returns one of the following http status code:

| http code  | reason | 
| --- | --- | 
| 401 | If the user is unauthorized | 
| 500 | For others errors |

***
### Get users

`GET /api/users`

Allow to retrieve all the users.

* Callable only from logged user with the `admin` role

Request does not require input body.

| param | type | mandatory | where |
| --- | --- | --- | --- |
| Authorization | string | yes | header |

TODO

***
### Delete users

`DELETE /api/users/:id

Allow to delete a user
* Callable only from logged user
* User with `customer` role can delete only his user
* User with `admin` role can delete any user

TODO