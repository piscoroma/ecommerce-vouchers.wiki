### Create a voucher

`POST /api/vouchers`

Allow to create a voucher.

* Callable only from logged user with `admin` role
* Prices can be added later through the update voucher api

| param | type | mandatory | where |
| --- | --- | --- | --- |
| name | string | yes | body |
| description | string | no | body |
| brandName | string | yes | body |
| prices | array of number | yes | body |
| Authorization | string | yes | header |

Example of input body:

```json
{
    "name": "buono benzina",
    "description": "acquista il tuo buono benzina",
    "brandName": "agip",
    "prices": [20, 40, 60, 80, 100]
}
```
If the voucher has been created successfully, it returns the http status code 200 and the voucher id in the response.

Response params:

| param  | type | mandatory |
| --- | --- | --- | 
| id | number | yes |

For example:

```json
{
    "id": 2
}
```

If the creation of voucher fails, it returns one of the following http status code:

| http code  | reason | 
| --- | --- | 
| 400 | If validation of input data fails |
| 401 | If the user is unauthorized |
| 500 | If creation fails and for others errors |

***
### Get voucher

`GET /api/vouchers/:id`

Allow to retrieve a voucher

* Callable only from logged user

Request does not require input body.

| param | type | mandatory | where |
| --- | --- | --- | --- |
| Authorization | string | yes | header |

It returns the http status code 200 and the voucher in the response.

Response params:

| param  | type | mandatory |
| --- | --- | --- | 
| name | string | yes |
| description | string | yes |
| brand | object | yes |
| brand -> name | string | yes |
| prices | array | yes |
| photos | array | yes |
| photos -> imageName | string | yes |
| photos -> imagePath | string | yes |

For example:

```json
{
    "name": "buono benzina",
    "description": "acquista il tuo buono benzina",
    "brand": {
        "name": "Agip"
    },
    "prices": [
        20,
        40,
        60,
        80,
        100
    ],
    "photos": [
        {
            "imageName": "image_3_1.png",
            "imagePath": "/media/"
        }
    ]
}
```

If the request fails, it returns one of the following http status code:

| http code  | reason | 
| --- | --- | 
| 401 | If the user is unauthorized | 
| 500 | For others errors |

***
### Get vouchers

`GET /api/vouchers<?brandName=name>`

Allow to retrieve all the vouchers.
Optionally it is possible to use the filter ?brandName=<name> to retrieve all the vouchers of a specific brand.

* Callable only from logged user

Request does not require input body.

| param | type | mandatory | where |
| --- | --- | --- | --- |
| Authorization | string | yes | header |

TODO

***
### Update voucher

`UPDATE /api/vouchers/:id

Allow to update a voucher
* Callable only from logged user with `admin` role

TODO

***
### Delete voucher

`DELETE /api/vouchers/:id

Allow to delete a voucher
* Callable only from logged user with `admin` role

TODO