To allow a user to perform checkout as a guest (i.e. without registering), the user will need to provide their phone no and enable guest checkout permission.

```
await UP_SDK.enableGuest({phone: <phone no>, name: <name>})
```
This enables specific phone no to perform guest checkout. To add this phone to your checkout session call `.update()` on your checkout session instance.
```
CheckoutSession.update({phone: <phone no>})
```
This step is required to perform the following actions in case of "guest checkout" flow.
* Generating bill:  `.makeBill()`  
* Placing order: `.placeOrder()`  
* Validating a coupon: `.validateCoupon()`

Suggested: [Ordering](https://github.com/urbanpiper/up-sdk-demo/wiki/Order)