# Product Catalog API

## 1. Project Description
This project is a simple **Product Display API** built using Node.js and Express.  
It provides endpoints to fetch product information, product categories, and in-stock products.  
A basic frontend page (`index.html`) fetches data from the API and displays it in a user-friendly format.

**Technologies Used:**
- Node.js
- Express.js
- HTML / CSS / JavaScript

---

## 2. Project Structure

product-catalog-api/
│
├── server.js # Main server file
├── package.json # Project dependencies
├── package-lock.json
├── .gitignore # Ignore node_modules and env
├── README.md
│
└── public/
└── index.html # Frontend page for displaying products


---

## 3. API Documentation

### GET `/products`
- **HTTP Method:** GET  
- **Description:** Returns a list of all products.  
- **Sample Response:**
```json
[
  {
    "id": 1,
    "name": "Laptop",
    "category": "Electronics",
    "price": 45000,
    "inStock": true
  },
  {
    "id": 2,
    "name": "Smartphone",
    "category": "Electronics",
    "price": 25000,
    "inStock": true
  }
]

GET /products/categories

HTTP Method: GET

Description: Returns a list of unique product categories.

Sample Response:

{
  "categories": ["Electronics", "Accessories", "Furniture", "Home"]
}

GET /products/instock

HTTP Method: GET

Description: Returns only products that are currently in stock.

Sample Response:

[
  {
    "id": 1,
    "name": "Laptop",
    "category": "Electronics",
    "price": 45000,
    "inStock": true
  },
  {
    "id": 2,
    "name": "Smartphone",
    "category": "Electronics",
    "price": 25000,
    "inStock": true
  }
]

4. Installation & Setup Instructions

Clone the repository

git clone 
cd product-catalog-api


Install dependencies

npm install


Run the server

node server.js


Access the API and frontend

API Endpoints:

http://localhost:3000/products

http://localhost:3000/products/categories

http://localhost:3000/products/instock

Frontend Page:

http://localhost:3000

5. GitHub Repository Link

GitHub Repository : 

6. Author Information

Name: Muhammed Febin