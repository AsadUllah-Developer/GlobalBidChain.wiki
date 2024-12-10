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

# GET /api/bids
  Retrieve bids for a specific request.

[
  {
    "seller_id": "123",
    "price": 50,
    "delivery_time": "3 days"
  }
]


---

### *6. Codebase Overview*

*Title:* Codebase Overview

*Content:*
markdown
# Codebase Overview

This section explains the architecture of the project and provides a brief overview of the main code components.

## Backend:
- Node.js with Express for the server.
- MongoDB for the database.
- JWT Authentication for user login.

## Frontend:
- React.js for the user interface.
- Axios for HTTP requests to the backend.

## File Structure:
bash
|-- /src
|   |-- /components
|   |-- /models
|   |-- /controllers


---

### *7. Architecture & Database Design*

*Title:* Architecture & Database Design

*Content:*
```markdown
# System Architecture

The platform follows a client-server architecture where the client communicates with the server via REST APIs.

## Database Design:
### Users Table
- user_id: Unique identifier for users.
- role: Buyer/Seller/Admin.

### Requests Table
- request_id: Unique identifier for requests.
- product_name: The name of the product requested.
- category: Product category.

### Bids Table
- bid_id: Unique identifier for bids.
- price: Price offered by the seller.
- seller_id: ID of the seller submitting the bid.