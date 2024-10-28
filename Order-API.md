### Add order

`POST /api/orders`

Allow to order of one or more vouchers.

* Callable only from logged user
* User shall have all personal data filled

| param | type | mandatory | where |
| --- | --- | --- | --- |
| voucherSelected | array | yes | body |
| voucherSelected-> id | number | yes | body |
| voucherSelected-> price | number | yes | body |
| voucherSelected-> qty | number | yes | body |
| Authorization | string | yes | header |

Example of input body:

```json
{
    "vouchersSelected": [
        {"id": 3, "price": 100, "qty": 1},
        {"id": 3, "price": 50, "qty": 2}
    ]
}
```
If the order is successfully, it returns the http status code 200 and the order id in the response.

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

If the order fails, it returns one of the following http status code:

| http code  | reason | 
| --- | --- | 
| 400 | If validation of input data fails |
| 401 | If the user is unauthorized |
| 500 | If the order fails and for others errors |

***
### Get order

`GET /api/orders/:id`

Allow to retrieve an order.

* Callable only from logged user
* User with _customer_ role can only retrieve his order
* User with _admin_ role can retrieve any order

Request does not require input body.

| param | type | mandatory | where |
| --- | --- | --- | --- |
| Authorization | string | yes | header |

It returns the http status code 200 and the order in the response.

Response params:

| param  | type | mandatory |
| --- | --- | --- | 
| id | number | yes |
| data | datetime | yes |
| totalPrice | number | yes |
| idUser | number | yes |
| vouchersOrdered | array | yes |
| vouchersOrdered -> idVoucher | number | yes |
| vouchersOrdered -> price | number | yes |
| vouchersOrdered -> codeGenerated | number | yes |

For example:

```json
{
    "id": 2,
    "date": "2024-10-27T19:30:36",
    "totalePrice": 200,
    "idUser": 2,
    "vouchersOrdered": [
        {
            "idVoucher": 3,
            "price": 50,
            "codeGenerated": "9c6e8394-9d67-4155-9f5c-c1cd5a5463fb"
        },
        {
            "idVoucher": 3,
            "price": 50,
            "codeGenerated": "6f1b2308-6ccb-4b94-98ac-bf2a34840526"
        },
        {
            "idVoucher": 3,
            "price": 100,
            "codeGenerated": "5afb256a-4acbf-4354-66ac-rGF534840546"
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
### Get orders

`GET /api/orders`

Allow to retrieve all the orders of an user.

* Callable only from logged user
* User with _customer_ role can only retrieve only his orders
* User with _admin_ role can use the filter ?idUser=<id> to retrieve all the orders by a specific user

Request does not require input body.

| param | type | mandatory | where |
| --- | --- | --- | --- |
| Authorization | string | yes | header |

TODO