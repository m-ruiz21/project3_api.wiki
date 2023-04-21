# Table of Contents
[/orders](#orders)
- [Create Order](#create-order)
    - [Create Order Request](#create-order-request)
    - [Create Order Response](#create-order-response)
- [Get Order](#get-order)  
    - [Get Order Request](#get-order-request)  
    - [Get Order Response](#get-order-response)
- [Get All Orders](#get-all-orders)  
    - [Get All Orders Request](#get-all-orders-request)
    - [Get All Orders Response](#get-all-orders-response)
- [Update Order](#update-order)
    - [Update Order Request](#update-order-request)
    - [Update Order Response](#update-order-response)
- [Delete Order](#delete-order)
    - [Delete Order Request](#delete-order-request)
    - [Update Order Response](#delete-order-response)

[/menu-item](#menu-item)
- [Create Menu Item](#create-menu-item)
    - [Create Menu Item Request](#create-menu-item-request)
    - [Create Menu Item Response](#create-menu-item-response)
- [Get Menu Item](#get-menu-item-by-name)
    - [Get Menu Item Request](#get-menu-item-request)
    - [Get Menu Item Response](#get-menu-item-response)
- [Get All Menu Items](#get-all-menu-items)
    - [Get All Menu Items Request](#get-all-menu-items-request)
    - [Get All Menu Items Response](#get-all-menu-items-response)
- [Update Menu Item](#update-menu-item)
    - [Update Menu Item Request](#update-menu-item-request)
    - [Update Menu Item Response](#update-menu-item-response)
- [Delete Menu Item](#delete-menu-item)
    - [Delete Menu Item Request](#delete-menu-item-request)
    - [Update Menu Item Response](#delete-menu-item-response)

[/cutlery](#cutlery)
- [Create Cutlery Item](#create-cutlery-item)
    - [Create Cutlery Item Request](#create-cutlery-item-request)
    - [Create Cutlery Item Response](#create-cutlery-response)
- [Get Cutlery Item](#get-cutlery-by-name)
    - [Get Cutlery Item Request](#get-cutlery-request)
    - [Get Cutlery Item Response](#get-cultery-response)
- [Get All Cutlery Items](#get-all-cutlery-items)
    - [Get All Cutlery Items Request](#get-all-cutlery-items-request)
    - [Get All Cutlery Items Response](#get-all-cutlery-items-response)
- [Update Cutlery Item](#update-cutlery-item)
    - [Update Cutlery Item Request](#update-cutlery-item-request)
    - [Update Cutlery Item Response](#update-cutlery-item-response)
- [Delete Cutlery Item](#delete-cutlery-item)
    - [Delete Cutlery Item Request](#delete-cutlery-item-request)
    - [Update Cutlery Item Response](#delete-cultery-item-response)

[/inventory ](#inventory)
- [Get All Inventory](#get-all-inventory)
    - [Get All Inventory Request](#get-all-inventory-request)
    - [Get All Inventory Response](#get-all-inventory-response)
- [Delete Inventory](#delete-inventory)
    - [Delete Inventory Request](#delete-inventory-request)
    - [Update Inventory Response](#delete-inventory-response)

[/reports](#reports)
- [Get X Report](#get-x-report)
    - [Get X Report Request](#get-x-report-request)
    - [Get X Report Response](#get-x-report-response)
- [Get Z Report](#get-z-report)
    - [Get Z Report Request](#get-z-report-request)
    - [Get Z Report Response](#get-z-report-response)  
- [Get Excess Report](#get-excess-report)
    - [Get Excess Report Request](#get-excess-report-request)
    - [Get Excess Report Request](#get-excess-report-request)
- [Get Sales Report](#get-sales-report)
    - [Get Sales Report Request](#get-sales-report-request)
    - [Get Sales Report Request](#get-sales-report-request)

# /orders
## Create Order

### Create Order Request

```js
POST /orders
```

```json
{
    "items": [
        "brown rice",
        "falafel",
        "drink",
        "tomato",
        "tahini"
    ]
}
```

### Create Order Response

#### Successful Creation
```js
201 Created
```

Returns: created object
Example:
```json
{
    "id": "74e359a6-d187-11ed-bf45-00155d04d6fd",
    "date_time": "2022-03-07 08:44:06.172087",
    "items": [
        "brown rice",
        "falafel",
        "drink",
        "tomato",
        "tahini"
    ],
    "price" : 8.34
}
```

#### Error
Will return error code + message.

Example:
```js
400 Bad Request
```
```json
{
    "error" : "Menu Item with name 'turkey' is not a valid Menu Item"
}
```

## Get Order

### Get Order Request
```js
GET /orders/{id}
```

### Get Order Response

#### Successful Request 
```js
200 Ok 
```

Returns: requested object
Example:
```json
{
    "id": "74e359a6-d187-11ed-bf45-00155d04d6fd",
    "date_time": "2022-03-07 08:44:06.172087",
    "items": [
        "brown rice",
        "falafel",
        "drink",
        "tomato",
        "tahini"
    ],
    "price" : 8.34
}
```

#### Error
Will return error code + message.

Example:
```js
404 Not Found 
```
```json
{
    "error" : "Order with id '69420' not found"
}
```

## Get All Orders

### Get All Orders Request
```js
GET /orders
```

**Parameters**: pageNumber=1, pageSize=100 

### Get All Orders Response

#### Successful Request 
```js
200 Ok 
```

Returns: all orders as list of order objects 

#### Error
Will return error code.

Example:
```js
500 Internal Server Error 
```

## Update Order

### Update Order Request
```js
PUT /orders/{id}
```
```json
{
     "id": "74e359a6-d187-11ed-bf45-00155d04d6fd",
    "date_time": "2022-03-07 08:44:06.172087",
    "items": [
        "brown rice",
        "falafel",
        "drink",
        "tomato",
    ]
}
```

### Update Order Response

#### Successful Update 
```js
200 Ok 
```
Returns: updated object
Example:
```json
{
    "id": "74e359a6-d187-11ed-bf45-00155d04d6fd",
    "date_time": "2022-03-07 08:44:06.172087",
    "items": [
        "brown rice",
        "falafel",
        "drink",
        "tomato",
    ],
    "price" : 8.34
}
```

#### Error
Will return error code + message.

Example:
```js
404 Not Found 
```
```json
{
    "error" : "Order with id '69420' not found"
}
```

## Delete Order

### Delete Order Request
```js
DELETE /orders/{id}
```

### Delete Order Response

#### Successful Deletion 
```js
204 No Content 
```

#### Error
Will return error code + message.

Example:
```js
404 Not Found 
```
```json
{
    "error" : "Order with id '69420' not found"
}
```

# /menu-item
## Create Menu Item 

### Create Menu Item Request

```js
POST /menu-item
```

```json
{
    "name": "tortilla",
    "category": "base",
    "price": 1.00,
    "quantity": 2000,
    "Cutlery": [
        "plate"
    ]
}
```

### Create Menu Item Response

#### Successful Creation
```js
201 Created
```

Returns: created object
Example:
```json
{
    "name": "tortilla",
    "category": "base",
    "price": 1.00,
    "quantity": 2000,
    "Cutlery": [
        "plate"
    ]
}
```

#### Error
Will return error code + message.

Example:
```js
400 Bad Request
```
```json
{
    "error" : "Menu Item with name 'brown rice' already exists"
}
```

## Get Menu Item By Name 

### Get Menu Item Request
```js
GET /menu-item/{name}
```

### Get Menu Item Response

#### Successful Request 
```js
200 Ok 
```

Returns: requested object
Example:
```json
{
    "name": "tortilla",
    "category": "base",
    "price": 1.00,
    "quantity": 2000,
    "Cutlery": [
        "plate"
    ]
}
```

#### Error
Will return error code + message.

Example:
```js
404 Not Found 
```
```json
{
    "error" : "Menu Item 'Monster Energy' not found"
}
```

## Get All Menu Items 

### Get All Menu Items Request
```js
GET /menu-item
```

### Get All Menu Items Response

#### Successful Request 
```js
200 Ok 
```

Returns: all menu items by category
Example:
```json
{
    "base": [
        {
            "name": "tortilla",
            "category": "base",
            "price": 1.00,
            "quantity": 2000,
            "Cutlery": [
                "plate"
            ]
        },
        {
            "name": "brown rice",
            "category": "base",
            "price": 0.00,
            "quantity": 1000,
            "Cutlery": [
                "plate",
                "fork"
            ]
        }
    ],
    "topping": [
        {
            "name": "tomato",
            "category": "topping",
            "price": 0.00,
            "quantity": 1000,
            "Cutlery": []
        }
    ]
}
```

#### Error
Will return error code.

Example:
```js
500 Internal Server Error 
```

## Update Menu Item 

### Update Menu Item Request
```js
PUT /menu-item/{name}
```
```json
{
    "name": "brown rice",
    "category": "base",
    "price": 0.00,
    "quantity": 1001,
    "Cutlery": [
        "plate",
        "fork"
    ]
}
```

### Update Menu Item Response

#### Successful Update 
```js
200 Ok 
```
Returns: updated object
Example:
```json
{
    "name": "brown rice",
    "category": "base",
    "price": 0.00,
    "quantity": 1001,
    "Cutlery": [
        "plate",
        "fork"
    ]
}
```

#### Error
Will return error code + message.

Example:
```js
404 Not Found 
```
```json
{
    "error" : "Menu Item 'burrito' not found"
}
```

## Delete Menu Item 

### Delete Menu Item Request
```js
DELETE /menu-item/{name}
```

### Delete Menu Item Response

#### Successful Deletion 
```js
204 No Content 
```

#### Error
Will return error code + message.

Example:
```js
404 Not Found 
```
```json
{
    "error" : "Menu Item 'cow' not found"
}
```

# /cutlery
## Create Cutlery Item 

### Create Cutlery Item Request

```js
POST /cutlery
```

```json
{
    "name": "plate",
    "quantity": 1000
}
```

### Create Menu Item Response

#### Successful Creation
```js
201 Created
```

Returns: created object
Example:
```json
{
    "name": "plate",
    "quantity": 1000
}
```

#### Error
Will return error code + message.

Example:
```js
400 Bad Request
```
```json
{
    "error": "Cutlery Item with name 'plate' already exists"
}
```

## Get Cutlery By Name 

### Get Cutlery Request
```js
GET /cutlery/{name}
```

### Get Cutlery Response

#### Successful Request 
```js
200 Ok 
```

Returns: requested object
Example:
```json
{
    "name": "plate",
    "quantity": 1000
}
```

#### Error
Will return error code + message.

Example:
```js
404 Not Found 
```
```json
{
    "error": "Cutlery Item 'Cow' not found"
}
```

## Get All Cutlery Items 

### Get All Cutlery Items Request
```js
GET /cutlery
```

### Get All Menu Items Response

#### Successful Request 
```js
200 Ok 
```

Returns: list of cutlery
Example:
```json
{
    [
       {
            "name": "plate",
            "quantity": 1000
        },
        {
            "name": "bowl",
            "quantity": 1000
        }
    ]
}
```

#### Error
Will return error code.

Example:
```js
500 Internal Server Error 
```

## Update Cutlery Item

### Update Cutlery Item Request
```js
PUT /cutlery
```
```json
{
    "name": "plate",
    "quantity": 2000
}
```

### Update Menu Item Response

#### Successful Update 
```js
200 Ok 
```
Returns: updated object
Example:
```json
{
    "name": "plate",
    "quantity": 2000
}
```

#### Error
Will return error code + message.

Example:
```js
404 Not Found 
```
```json
{
    "error": "Cutlery Item 'burrito' not found"
}
```

## Delete Cutlery Item 

### Delete Cutlery Request
```js
DELETE /cutlery/{name}
```

### Delete Cutlery Response

#### Successful Deletion 
```js
204 No Content 
```

#### Error
Will return error code + message.

Example:
```js
404 Not Found 
```
```json
{
    "error": "Cutlery Item 'cow' not found"
}
```

# /inventory

## Get All Inventory

### Get All Inventory Request
```js
GET /inventory
```

### Get All Inventory Response

#### Successful Request 
```js
200 Ok 
```

Returns: all inventory
Example:
```json
{
    [
        {
            "name": "tortilla",
            "type": "menu item",
            "quantity": 2000,
        },
        {
            "name": "brown rice",
            "type": "menu item",
            "quantity": 1000,
        },
        {
            "name": "bowl",
            "type": "cutlery",
            "quantity": 2000,
        }
    ]
}
```

#### Error
Will return error code.

Example:
```js
500 Internal Server Error 
```

## Delete Inventory 

### Delete Inventory Request
```js
DELETE /inventory
```
```json
{
    "name": "plate",
    "type": "cutlery"
}
```

### Delete Inventory Response

#### Successful Deletion 
```js
204 No Content 
```

#### Error
Will return error code + message.

Example:
```js
404 Not Found 
```
```json
{
    "error": "Inventory Cutlery 'hand' not found"
}
```

# Reports #
## Get X Report
### Get X Report Request
```js
GET /reports/xreport
```
### Get X Report Response
#### Successful Request
```js
200 Ok 
```
```json
{
     "sales": 1240.21
}
```
#### Failed Request
Will return error code and error.

Example:
```js
500 Internal Server Error 
```
```json
{
    "error": "internal error occurred when getting x report"
}
```

## Get Z Report
### Get Z Report Request
```js
GET /reports/zreport
```
parameters: pageNumber = 100, pageSize = 50

### Get Z Report Response
### Successful Request
Returns 200 response and sales history.

```js
200 Ok 
```
```json
{
   [
     "02-28-2022": 1391.03,
     "03-01-2022": 1121.02,
     "04-02-2022": 1191.04,
     "05-03-2022": 1691.08,
     "06-04-2022": 2391.43
   ]
}
```

### Failed Request
Will return error code and error.

Example:
```js
500 Internal Server Error 
```
```json
{
    "error": "internal error occurred when getting z report"
}
```

## Get Excess Report
### Get Excess Report Request
```js
POST /reports/excess-report
```

```json
{
    "fromDate": "2023-03-21"  
}
```

#### Successful Request
```js
200 Ok 
```
```json
{
  [
    {
        "menuItemName": "extra meat",
        "quantity": 2000,
        "amountSold": 0
    },
    {
        "menuItemName": "extra dressing",
        "quantity": 2000,
        "amountSold": 0
    }
  ]
}
```
#### Failed Request
Will return error code and error.

Example:
```js
500 Internal Server Error 
```
```json
{
    "error": "internal error occurred when getting excess report"
}
```

## Get Sales Report
### Get Sales Report Request
```js
POST /reports/sales-report
```

```json
{
    "startDate": "2023-03-21",
    "endDate": "2023-02-21",
    "menuItem": "pita"
}
```

#### Successful Request
```js
200 Ok 
```
```json
{
  [
    {
        "sold": 139,
        "date": "2023-01-21T00:00:00"
    },
    {
        "sold": 131,
        "date": "2023-01-22T00:00:00"
    },
    {
        "sold": 77,
        "date": "2023-01-23T00:00:00"
    },
    {
        "sold": 155,
        "date": "2023-01-24T00:00:00"
    },
    {
        "sold": 0,
        "date": "2023-01-25T00:00:00"
    }
  ]
}
```
#### Failed Request
Will return error code and error.

Example:
```js
500 Internal Server Error 
```
```json
{
    "error": "internal error occurred when getting sales report"
}
```