## Start with a checkout session  

Create a checkout session:
`let c = UP_SDK.checkoutSession(params)`  
Params (opptional):  
```
{
  fullfilmentmode:<delivery|pickup>,
  cart:<cartObj>
}
```
NOTE: `cartObj` - (`c.getCart().data`) can be stored in localStorage to re-initiate the old checkout session.  

You can update the value anytime by calling `c.update(params)`  

## Set a store in your checkout session:  
`.setStore(storeObj)` - Read more about [Stores](https://github.com/urbanpiper/up-sdk-demo/wiki/Stores/)  
`.getSelectedStore()` - will return selected store.  

Complete checkout process is described in 3 pages:  
* [Catalogue](https://github.com/urbanpiper/up-sdk-demo/wiki/Catalogue)  
* [Cart](https://github.com/urbanpiper/up-sdk-demo/wiki/Cart)  
* [Order process](https://github.com/urbanpiper/up-sdk-demo/wiki/Order)  
