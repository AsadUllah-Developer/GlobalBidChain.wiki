# API Documentation

[quicksell.com] exposes a RESTful API to interact with the platform programmatically.

## Endpoints

### 1. POST /api/request
Submit a product request as a buyer.

*Request:*
```json
{
  "product_name": "Panadol",
  "quantity": 100,
  "category": "Pharmaceutical"
}