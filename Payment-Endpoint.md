## Create a new Payment

To create a new Payment we need to **POST** a content in **JSON** format

```json
curl -i 
-X POST http://localhost:8080/payeasy/payments/payment \
-H "Content-Type:application/json"
-d 
'{
  "intent":"SALE",
  "payer":{
    "paymentMethod":"CREDIT_CARD",
    "fundingInstruments":[
      {
        "creditCard":{
          "number":"4417119669820331",
          "type":"visa",
          "expireMonth":11,
          "expireYear":2018,
          "cvv2":"874",
          "firstName":"Betsy",
          "lastName":"Buyer",
          "billingAddress":{
            "line1":"111 First Street",
            "city":"Saratoga",
            "state":"CA",
            "postalCode":"95070",
            "countryCode":"US"
          }
        }
      }
    ]
  }
 } ' \

```

Will return something similar to following:

```bash
HTTP/1.1 201 Created
Connection: keep-alive
X-Powered-By: Undertow/1
Server: WildFly/8
Location: http://localhost:8080/payeasy/payments/payment/2
Content-Length: 0
Date: Wed, 02 Mar 2016 12:23:15 GMT
```