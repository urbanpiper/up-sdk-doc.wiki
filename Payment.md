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
This method calls Raaorpay's web-sdk. If you want to override Razorpay's default config, pass option object while initializing SDK init.  
```
UP_SDK.init({
    "BIZ_ID": 64865367,
    "API_KEY": "56685094e7a914c72418440a80e7446b4de0bdc0",
    "USERNAME": "biz_adm_clients_HiwVNsxkuRxE",
    "ENV": "staging",
    "LANG":"jp",
    "RZR_CONFIG": <razorpay_config>
});
```