### Register an user

`POST /api/register`

Allow to register an user to the app.

* Registration using an existent username is not allowed
* Registration using an existent email is not allowed

| param | type | mandatory |
| --- | --- | --- |
| username | string | yes |
| password | string | yes |
| email | string | yes | 

Example of input body:

`{`
    `"username": "customer",`
    `"password": "qwe123",`
    `"email": "test@456.it"`
`}`

It return one of the following status code:
| http code  | reason | 
| --- | --- | 
| 200 | If registration is successfully |
| 400 | If validation of input data fails | 
| 500 | If registration failes and for others errors |

***
### Login

`POST /api/login`

Allow to register an user to the app

| param | type | mandatory |
| --- | --- | --- | 
| username | string | yes |
| password | string | yes |

Example of input body:

`{`
    `"username": "customer",`
    `"password": "qwe123"`
`}`

It return one of the following status code:
| http code  | reason | 
| --- | --- | 
| 200 | If login is successfully |
| 400 | If validation of input data fails | 
| 500 | If login fails and for others errors | 
