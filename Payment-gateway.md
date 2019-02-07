## Razorpay integration:  
To use _razorpay_ just drop the _razorpay_ script  
`<script src="https://checkout.razorpay.com/v1/checkout.js"></script>` in your html.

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
This method calls Raaorpay's web-sdk internally. If you want to override Razorpay's default config, call `UP_SDK.setRazorPayConfig(options)` and  pass option object.  
Example:  
```
{
	"currency": "INR",
	"name": "PIPERCAFE",
	"description": "Order payment",
	"image": "https://thepipercafe.com/images/logo.png?v=1.0",
	"theme": {
		"color": "#000"
	}
}
```
### Note: You must have to configure payment gateway in Quint (urbanpiper configuration platform).