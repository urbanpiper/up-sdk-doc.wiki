### Process order with payment gateway  
Types:     
1. [Integrated gateways](https://github.com/urbanpiper/up-sdk-demo/wiki/Payment-gateway#integrated-gateways) ([Razorpay](https://razorpay.com) and [Stripe](https://stripe.com)) - Web only  
2. [Redirection based payment gateways](https://github.com/urbanpiper/up-sdk-demo/wiki/Payment-gateway#redirection-based-payment-gateways)  

***

### Integrated gateways  
If the business is configured with Razorpay or Stripe PG, sdk will handle the payment flow internally. However, the payment gateway SDK needs to be initialized separately. Following script needs to be added in the HTML.  

-  **Razorpay**:   
`<script src="https://checkout.razorpay.com/v1/checkout.js" async></script>`  

-  **Stripe**:   
`<script src="https://js.stripe.com/v3/"></script>`
 
To place order with a payment gateway, call `.placeOrder` with 
```
{
    payment_option: "payment_gateway"
}
``` 
[Read More](https://github.com/urbanpiper/up-sdk-demo/wiki/Order#3-place-order)  
<br/><br/><br/><br/>

### Redirection based payment gateways  
Steps:   
1) Place a provisional order - Replace `placeOrder` with `placeProvisionalOrder` [Read more](https://github.com/urbanpiper/up-sdk-demo/wiki/Order)    
i.e.  `CheckoutSession.placeProvisionalOrder({payment_option:"payment_gateway"})`  
  
> Step 1 will place an order in urbanpiper system with order status (`awaiting_payment`)  

2) Use the `order_id` and `payment_url` from the response and redirect the user to the `paymentUrl` 
3) Once the payment is successful, it will redirect the user to `https://urbanpiper.com/pg/?status={status}`.  
4) If the `status === 3` -> Payment is successful and verified. Redirect the user to order confirmation page or error page based on the status.
> Step 3 and step 4 will update the order (order id) in urbanpiper system with order status (`<success|failed>`)#  