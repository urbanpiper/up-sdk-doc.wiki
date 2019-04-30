## Place order
Placing order involves two steps:  
Note: You should have an active checkout session. [Read more about checkout session](https://github.com/urbanpiper/up-sdk-demo/wiki/Checkout)

### Add/Remove coupon to order.   
* To add coupon, call `c.addCoupon({coupon:<coupon code>, phone:<phone no>})`  
> Phone is required, if user is not loggedin.  

* To remove the coupon from your order, call `c.removeCoupon()`  

**Note:** After adding/removing coupon you have to call `makeBill()`


### 1) Preprocess the order to create a bill.
`c.makeBill()` - This creates a bill object.

**Important:** The bill object will contain the available payment options for that specific order. User should not be allowed to select any other payment option while placing an order.

However, this values can be overridden by passing the obj in `.makeBill`.   
`c.makeBill` will always have to be called before calling placing order.  
`c.makeBill` will return the bill which includes all required information that can be shown in UI.  

NOTE: Any charges, total, taxes should not be calculated client side. Information will be available in the response of `c.makeBill`. Or the last generated bill can be accessed by calling `.getBill`  

### 2) Set delivery address:  
If fulfillment mode is `delivery` you must provide a valid address:  
You can call `c.setAddress(param)` where params can be:  
[Read more about user addresses](https://github.com/urbanpiper/up-sdk-demo/wiki/User)  

For logged in user param is `{address_id}`:  
```
{
     address_id:<address_id>
}
```

For guest user the param is:  
```
{
     address_1:<address line 1>,
     address_2:<address line 2 | Opptional>,
     sub_locality: <sub locality>,
     city: <city>,
     pin: <pin | Opptional>,
     lat: <latitude | Opptional>, 
     lng: <longitude | Opptional>     
}
```

### 3) Place order:  
`c.placeOrder(params)`  
Params:
```
{
    phone: <phone no>,
    payment_option: <cash | wallet | payment_gateway>,
    delivery_datetime: <timestamp>,
    instructions: <instructions>
}
```  
**Important** :  
Phone is required in payload if it's a guest checkout.  
How to use [Payment gateway](https://github.com/urbanpiper/up-sdk-demo/wiki/Payment-gateway).

On success, ideally `c.destroyCart` should be called.

_NOTE: `c` is an active checkout instance_