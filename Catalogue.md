Make sure, there is an active checkout session. [Read more](https://github.com/urbanpiper/up-sdk-demo/wiki/Checkout/)

```
let c = UP_SDK.checkoutSession(params)
```  

**Note:**  
1. The cart and checkout related information need to be stored client-side to save session or maintain app state on refresh. `{cart, store}` can be passed as params in `checkoutSession` to re-initiate old checkout session.  

2. All methods are promise based.


## Get category  
```
.getAllCategories()
``` 
This will return all categories.  


```
.getStoreCategories()
``` 
This will return all categories of the store.  

Read more about [Stores](https://github.com/urbanpiper/up-sdk/wiki/Stores/)  

## Get Items  
```
.getItems({category_id})
``` 
This will return all the items of the category having id `category_id`.  

## Get item details  
```
.getItemDetails({item_id})
``` 
This will return items detail of the item having id `item_id`.  

## Search items  
```
.searchItems({keyword})
``` 
If store is set, it will search items in the the store.  

**Note:** All methods are promise based.

## [NEXT - Cart related methods](https://github.com/urbanpiper/up-sdk-demo/wiki/Cart)