## Razorpay integration:  
To use _razorpay_ just drop the _razorpay_ script `<script src="https://checkout.razorpay.com/v1/checkout.js"></script>` in your html.

To invoke Razorpay, just call `.placeOrder(param)` with `{payment_option:"payment_gateway"}` in param.  
`param` is:  
```
{
    phone: <phone no>,
    payment_option: "payment_gateway",
    delivery_datetime: <time in millisecond>,
    instructions: ""
}
```

