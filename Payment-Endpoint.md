## Create a new Payment

To create a new Payment we need to **POST** a content in **JSON** format

```json
curl -i -X POST http://localhost:8080/payeasy/payments/payment \
      -d '{"intent": "sale"}' \
      -H "Content-Type:application/json"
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