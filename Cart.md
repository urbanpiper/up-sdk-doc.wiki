To use cart methods, `checkoutSession` object is required. Can be created by `let c = UP_SDK.checkoutSession(params)`
[Read more about checkout session](https://github.com/urbanpiper/up-sdk-demo/wiki/Checkout)

## Add item to cart:  
`c.addToCart(itemObj, qty)` - this takes `itemObj` as first argument and `qty` as second argument (opptional). Default value of `qty` is 1;
`itemObj` has to be a valid item obj.  

## Remove item from cart:  
`c.removeFromCart(id, qty)` - this takes `id` as first argument and `qty` as second argument (opptional). Default value of `qty` is 1;

## Add compound item to cart:  
**NOTE:** currently SDK supports validation only for option groups. 
It's recommended to handle the validation explicitly for n-level.  

Items having options and nested options are called compound item.  
Adding a compound item to cart involves 2 steps:  

### 1. Create a compound item object.  
* Create instance - `let ci = c.createCompoundItem(itemObj)`  
* Add options to item  - `ci.addToOptions({id, group_id})`  
* Remove options from item - `ci.removeFromOptions({id, group_id})`  

### 2. Check validity.  
`ci.isValid()` - This checks if the options satisfies the minimum selectables.  

### 2. Add it to cart.  
* Add compound item to cart - `c.addToCart(ci.getItemData(), qty)`  


## Get cart obj:  
`c.getCart()` - this will return cart object with related informations.  
i.e.
```
{
    "success": true,
    "data": {
        "items": [
            {
                "id": 123,
                "item_title": "dummy item",
                "quantity": 4,
                "item_price": 250 
            }
        ],
        "total": 250
    }
}
```

## [NEXT - Process order](https://github.com/urbanpiper/up-sdk-demo/wiki/Order)