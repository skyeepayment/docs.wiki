
#   Skyee Accommodation / Tuition Integration Guide (Offline Bank Transfer) 

>Note: This guide is intended to be used for integration with Skyee’s Accommodation/Tuition collection service via OfflineBank Transfer.
>
If you intend to integrate Skyee's collection service into your website, you will need to do the following steps:

    1. Acquire a merchantId from Skyee's account manager.
    2. Acquire an appId from Skyee's account manager.
    3. Get a certificate key from Skyee so you can verify the message signature sent by Skyee.
    4. Issue a certificate key to Skyee so Skyee can verify the message signature sent with your request.

With the above information ready, a general payment process would be like:

   1. You use all the information that you are given to create a link, where your payer will click and be brought to a Skyee hosted web page. Link format is like the following:

``` 
https://pay.skyeepayment.com/web/pay?merchantId=123&appId=984342&orderId=12345-12345767-12345677&orderTime=15583942134&c1=GBP&c2=CNY&amt1=1023111&amt2=9484213&productId=10000&notificationUrl=https://merchant.com&sign=URgwbxHfL%2FE3YNiIBpP0vbL1UPtvbsqfAvGMpLFo5nIW2Bq786Mi0uLrvsI
```

2. Within the Skyee hosted web page, Skyee will display the following information to the payer:

* OrderId from the merchant
* Payment amount in its original currency
* Payment amount to be collected in CNY format
* Time the order was created  
    
    **The payer will be asked to provide all necessary information on the page and submit all files.**
    
3. Once everything submitted, Skyee will display the account detail which can serve as the payee account for the payer transfer fund to. As this is an offline bank transfer, Skyee will also generate and display a PIN code which the payer MUST put together with the transfer in the comment or note field, for Skyee to identify the payment. A Unique Pin code will be associated with an order from the merchant and the PIN code will expire in 48 hours, which should be enough for the payer to complete the bank transfer.

##  Parameter details:
```
https://pay.skyeepayment.com/web/pay?merchantId=123&appId=984342&orderId=12345-12345767-12345677&orderTime=15583942134&c1=GBP&c2=CNY&amt1=1023111&amt2=9484213&productId=10000&notificationUrl=https://merchant.com&sign=URgwbxHfL%2FE3YNiIBpP0vbL1UPtvbsqfAvGMpLFo5nIW2Bq786Mi0uLrvsI
```
* merchantId: a unique ID given by Skyee to identify the merchant. required
* appId: a unique ID for each company, one company may have multiple appID to identify differnet payment methods/products/scenarios, issued after KYCC done. required
* orderId: the merchant’s order number. required
* payType: This is the payment method option. 
* orderTime: when is this order created,UTC. Timestamp, e.g. 15583942134. required
* productId: the accommodation's productId is 10000. required 
* c1: Original currency in GBP/USD/AUD/NZD/EUR. required
* c2: Collection currency which will be CNY. required
* amt1: Original amount to display to the student. required  
* amt2: CNY collection amount which Skyee will collect from the student. required   
* notificationUrl: The URL where we will push async notifications, so the merchant could receive payment result if it's generated a bit later. 
* sign: Signature encrypted using RSA(SHA1WithRSA) signature。
```
amt1=1023111&amt2=9484213&appId=984342&c1=GBP&c2=CNY&merchantId=123&notificationUrl=https://merchant.com&orderId=12345-12345767-12345677&orderTime=15583942134&productId=10000
```

RSA(SHA1WithRSA) signature logic:
1. The signature string consists of key-value pairs for non-empty fields.
2. All fields participating in the signature, sorted by the Ascii code of the field name, are concatenated into a string using the key-value pair format of the URL (i.e., key1=value1&Key2=value2).
3. The merchant sign the signature string using the merchant's RSA private key. (Example: sign=rsa(string.getbyte("utf-8"),cusRsaPrivateKey); )
4. The merchant appends the signature to the "sign" field in the URL, which will be verified by Skyee using the merchant's public RSA key(Cert Format:PKCS#8 Pem).

## Notification:
Skyee needs a URL endpoint which Skyee could send payment notification to. It’s a POST request to inform the merchant of the payment status, a code sample would be like following:

```
POST "notificationUrl" HTTP/1.1 Content-Type: application/x-www-form-urlencoded

merchantId=8731769123&appId=758353&payType=offlineTransfer&orderId=12345-12345767-12345677&orderTime=15583942134&productId=10000&orderStatus=paid&c1=GBP&c2=CNY&amt1=1023111&amt2=9484213&errorCode=xxx&sign=URgwbxHfL%2FE3YNiIBpP0vbL1UPtvbsqfAvGMpLFo5nIW2Bq786Mi0uLrvsI    
```
In the POST, the following parameters will be sent:

* merchantId
* appId
* payType
* orderId
* orderTime
* productId
* c1
* amt1
* c2
* amt2
* orderStatus
* errorCode
* sign

For order status  

* Paid: the amount of CNY has been well received.
* PaymentFailed: within 48 hours the payment is not received, please be noted the notification itself may be sent after 48 hours timeframe.
* Refund: for some reason Skyee has to make a refund to the student
* Settled: the payment has been sent to the merchant

