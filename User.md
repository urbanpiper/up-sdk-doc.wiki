## List of methods:  
_NOTE_: This will throw an error if the user is not logged in.  

| Methods  | Type | Params | Description |
| ------------- |  ------------- | ------------- | -----------|
| `getUserInfo`  | GET | --  | Return user information |
| `getOrderHistory` | GET  | --  | Get order history of a user |
| `setUserInfo`  | POST | `name*`, `email*`, `birthday`, `anniversary`, `gender`  | Update user information |
| `saveUserAddress`  | POST | `tag*`, `sub_locality*`, `lat*` , `lng*`, `address_1*`, `address_2`, `pin`  | Save address of a user |  

**Note:**  
(*) required param  
All methods return a promise.


### Get user information  

`getUserInfo` - return user informations.  

Sample response:  
```
{
  success: true,
  data: {
     "addresses": [],
     "balance": 0,
     "email": "",
     "name": "Mukesh Biswas",
     "phone": "+919833010430",
     "points": 0,
     "signup_date": 1542102597000,
     "total_order_value": 0
  }
}
```
Here, `balance` is the amount that the user has in their **Wallet**.  

### Update user information  

`setUserInfo(params)` - this will update the user information.  The following information can be updated:  
1) Name
2) Email
3) Birthday
4) Anniversary,
5) Gender 

Required params:  
```
{
   name: <String>,
   email: <String>,
   birthday: <Time in milli sec>,
   anniversary: <Time in milli sec>,
   gender: <String>,
}
```

### Get order history of a user  
`.getOrderHistory`  
