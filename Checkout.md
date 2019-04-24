## Basic checkout flow:
![](https://github.com/urbanpiper/up-sdk-demo/blob/master/checkout.png?raw=true)

## Start with a checkout session  

Create a checkout session:
`let c = UP_SDK.checkoutSession(params)`  
Params (opptional):  
```
{
  fullfilmentmode:<delivery|pickup>
}
``` 
To restore a saved checkout session, `c.setCart()` can be called with a valid cart object.  

_NOTE:_ Cart object - (`c.getCart().data`) can be stored in localStorage to re-use it later.  

You can update the value anytime by calling `c.update(params)`  

## Set a store in your checkout session:  
`.setStore(storeObj)` - Read more about [Stores](https://github.com/urbanpiper/up-sdk-demo/wiki/Stores/)  
`.getSelectedStore()` - will return selected store.  

Complete checkout flow is described in 3 section:  
* [Catalogue](https://github.com/urbanpiper/up-sdk-demo/wiki/Catalogue)  
* [Cart](https://github.com/urbanpiper/up-sdk-demo/wiki/Cart)  
* [Order process](https://github.com/urbanpiper/up-sdk-demo/wiki/Order)  
