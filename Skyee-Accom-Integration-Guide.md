
  <div class="stackedit__html">
# Skyee Accommodation / Tuition Integration Guide (Offline Bank Transfer)
> 
> 
> Note: This guide is intended to be used for integration with Skyee’s Accommodation/Tuition collection service via Offline Bank Transfer.


If you intend to integrate Skyee’s collection service into your website, you will need to do the following steps:


1. Acquire a merchantId from Skyee’s account manager.
1. Acquire an appId from Skyee’s account manager.
1. Get a certificate key from Skyee so you can verify the message signature sent by Skyee.
1. Issue a certificate key to Skyee so Skyee can verify the message signature sent with your request.


With the above information ready, a general payment process would be like:


1. You use all the information that you are given to create a link, where your payer will click and be brought to a Skyee hosted web page. Link format is like the following:


    https://pay.skyeepayment.com/?merchantId=123&amp;appid=984342&amp;ordernumber=12345-12345767-12345677&amp;ordertime=15583942134&amp;payType=2&amp;c1=GBP&amp;c2=CNY&amp;amt1=1023111&amp;amt2=9484213&amp;sig=URgwbxHfL%2FE3YNiIBpP0vbL1UPtvbsqfAvGMpLFo5nIW2Bq786Mi0uLrvsI


1. Within the Skyee hosted web page, Skyee will display the following information to the payer:


- Order number from the merchant
- Payment amount in its original currency
- Payment amount to be collected in CNY format
- Time the order was created  
    
    The payer will be asked to provide all necessary information on the page and submit all files.



1. Once everything submitted, Skyee will display the account detail which can serve as the payee account for the payer transfer fund to. As this is an offline bank transfer, Skyee will also generate and display a PIN code which the payer MUST put together with the transfer in the comment or note field, for Skyee to identify the payment. A Unique Pin code will be associated with an order from the merchant and the PIN code will expire in 48 hours, which should be enough for the payer to complete the bank transfer.


## Parameter details:
    https://pay.skyeepayment.com/?merchantId=123&amp;appid=984342&amp;ordernumber=12345-12345767-12345677&amp;ordertime=15583942134&amp;payType=2&amp;c1=GBP&amp;c2=CNY&amp;amt1=1023111&amp;amt2=9484213&amp;sig=URgwbxHfL%2FE3YNiIBpP0vbL1UPtvbsqfAvGMpLFo5nIW2Bq786Mi0uLrvsI


- merchantId: a unique ID given by Skyee to identify the merchant
- appid: each accommodation company’s ID, issued after KYCC done
- ordernumber: the merchant’s order number
- ordertime: when is this order created, UTC. Timestamp, e.g. 15583942134
- payType: 2 means offline bank transfer
- c1: Original currency in GBP/USD/AUD/NZD/EUR
- c2: Collection currency which will be CNY
- amt1: Original amount to display to the student  
    
    amt2: CNY collection amount which Skyee will collect from the student  
    
    sig: Signature encrypted using the following information


    mid=123&amp;appid=984342&amp;ordernumber=12345-12345767-12345677&amp;ordertime=15583942134&amp;paytype=2&amp;c1=GBP&amp;c2=CNY&amp;amt1=1023111&amp;amt2=9484213

Make sure you have all fields combined in the string even when they don’t have a value
## Notification:
Skyee needs a URL endpoint which Skyee could send payment notification to. It’s a POST request to inform the merchant of the payment status, a code sample would be like following:

    POST "notificationUrl" HTTP/1.1 Content-Type: application/x-www-form-urlencoded
    
    merchantId=8731769123&amp;appId=758353&amp;payType=2&amp;ordernumber=12345-12345767-12345677&amp;ordertime=15583942134&amp;orderstatus=paid&amp;sig=URgwbxHfL%2FE3YNiIBpP0vbL1UPtvbsqfAvGMpLFo5nIW2Bq786Mi0uLrvsI

In the POST, the following parameters will be sent:


- merchantId
- appId
- paytype
- ordernumber
- ordertime
- orderstatus
- sig


For order status  
&#10;For order status:


- paid: the amount of CNY has been well received.
- paymentfailed: within 48 hours the payment is not received, please be noted the notifiction itself may be sent after 48 hours timeframe.
- refund: for some reason Skyee has to make a refund to the student
- paymentsent: the payment has been sent to the merchant

</div>



