# E-Commerce Product & Order Management REST API

## Project Overview

This project is a backend REST API for an E-Commerce application developed using **Node.js, Express.js, and MongoDB**. It provides functionality for managing products, shopping carts, and customer orders.

## Technologies Used

- **Node.js** – JavaScript runtime environment.
- **Express.js** – Backend web framework.
- **MongoDB** – NoSQL database.
- **Mongoose** – MongoDB object modelling.
- **Postman** – API testing.
- **dotenv** – Environment variable management.

## Project Structure

```text
ecommerce-api/
│
├── models/
│   ├── Product.js
│   ├── Cart.js
│   └── Order.js
│
├── routes/
│   ├── productRoutes.js
│   ├── cartRoutes.js
│   └── orderRoutes.js
│
├── .env
├── .gitignore
├── server.js
├── package.json
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd ecommerce-api
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the root directory.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

Replace the MongoDB URI with your actual connection string.

### 4. Start the server

```bash
node server.js
```

The server will run at:

`http://localhost:5000`

## API Endpoints

### Product Management

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/products` | Add a product |
| GET | `/api/products` | Retrieve all products |
| GET | `/api/products/:id` | Retrieve a product by ID |
| PUT | `/api/products/:id` | Update a product |
| DELETE | `/api/products/:id` | Delete a product |

### Shopping Cart Management

Cart endpoints will be documented here after implementation.

### Order Management

Order endpoints will be documented here after implementation.

## Product Data Model

| Field | Type |
|---|---|
| productName | String |
| category | String |
| price | Number |
| stock | Number |
| description | String |
| createdAt | Date |

## Testing

The API can be tested using **Postman**.

1. Start the Node.js server.
2. Open Postman.
3. Enter the required API endpoint.
4. Select the appropriate HTTP method.
5. Provide JSON data when required.
6. Click Send and verify the response.

## Features

- RESTful API architecture.
- Product CRUD operations.
- MongoDB database integration.
- JSON request and response handling.
- Error handling and validation.

## Author

Developed as part of the FSD Mid-Term Assessment 2.

## License

This project is created for educational purposes.