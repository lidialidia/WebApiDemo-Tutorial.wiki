### Details for a customer and his list of orders ###

| Method | GET
| -------| ----------------------------
| URL    | ```/api/v1/customers/{id}```

### Parameters ###

| Parameter | Description | Parameter Type | Data Type
| ----------| ------------| ---------------| ---------
| id | The customer id | path | string

Status codes: 



* 200 OK
* 404 NotFound  

### Response (Status 200) ###
A customer with an array of orders

```
   {
    "Id":"06df40e6792843ed8a1958fe003f65bf",
    "Name":"Andrew Peters",
    "Email":"andrew@yahoo.com",
    "Orders":[{
        "Id":"8c37331e1d0e461fa1fa9c06df2168f3",
        "Price":8000.0,
        "CreatedDate":"2016-07-17T19:10:34.927"
       },
       {
        "Id":"a5b8d7a858724e2eb3dcb925710de1b9",
        "Price":2300.0,
        "CreatedDate":"2016-07-17T19:10:34.927"
       },
       {
        "Id":"cd05c78078f241e689e118f5612c1f45",
        "Price":4000.0,
        "CreatedDate":"2016-07-14T19:10:34.927"
       },
       {
        "Id":"d5f50be58a0a488cad26bfe02c39d3c9",
        "Price":800.0,
        "CreatedDate":"2016-07-15T19:10:34.927"
       }]
    }

```

### Error response (Status 404) ###

```

   {
    "Error":{
        "Message":"Customer not found",
        "Code":100
       }
   }
```
