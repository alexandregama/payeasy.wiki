## Create a new Payment

```json
curl -i -X POST http://localhost:8080/payeasy/payments/payment \
      -d '{"intent": "sale"}' \
      -H "Content-Type:application/json"
```