### Contents:   
* [Get categories](https://github.com/urbanpiper/up-sdk-demo/wiki/Catalogue#get-category)
* [Get items](https://github.com/urbanpiper/up-sdk-demo/wiki/Catalogue#get-items)
* [Get item details](https://github.com/urbanpiper/up-sdk-demo/wiki/Catalogue#get-item-details)
* [Search item](https://github.com/urbanpiper/up-sdk-demo/wiki/Catalogue#search-items)
* [Recommended items](https://github.com/urbanpiper/up-sdk-demo/wiki/Catalogue#recommended-items)

***


Make sure, there is an active checkout session. [Read more](https://github.com/urbanpiper/up-sdk-demo/wiki/Checkout/)

```
const c = UP_SDK.checkoutSession(params)
```  

**Note:**  
1. The cart and checkout related information needs to be stored client-side to retain app state.  
`{cart, store}` can be passed as params in `checkoutSession` to re-initiate old checkout session.  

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



## Get all items 
```
.getAllItems()
``` 
This will return all items.  


## Get item options
```
.getItemOptions({item_id})
``` 
This will return all options and option groups of the item having id `item_id`.  



## Get Deliverable Address
```
.getDeliverableAddress()
``` 
This will return all the deliverable addresses for the selected store.  


## Search items  
```
.searchItems({keyword})
``` 
If store is set, it will search items in the the store.  

## Recommended items
```
.getRecommendedItems(d)
``` 
You can pass both `location_id` and `items` array to get more specific recommendations.
Example:  
```
{
    items: [array of item ids],
    location_id: <store_id>
}
```

* If `items` is passed, it will return the recommended items associated with those items.
* If `location_id` is passed, the result will be filtered by the store.

PS: `.getRecommendedItems` response is same as of `.getItems` method.

## Submit Rating 
```
.submitRating({name, rating, order_id})
``` 


## [NEXT - Cart related methods](https://github.com/urbanpiper/up-sdk-demo/wiki/Cart)
