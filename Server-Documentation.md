# e-Commerence Server Documentation

## Overview
This is a e-commerence server App built using expressJs,Aws S3 and MongoDB

# Getting Started

## Prerequisites
Before starting, ensure you have the following installed:
- Node.js (>= 14.x)
- MongoDB
- AWS account (for using AWS S3)

## Installation
Follow these steps to set up the project locally:

1. Clone the repository:
   bash
   git clone https://github.com/navinujuri/eComm-Assignment
   cd eComm-Assignment

2. switch branch to server:
   bash
   git checkout server


3. pull branch to local:
   bash
   git pull origin <branch_name>

 

4. Install dependencies:
   bash
    npm i
   

5.Set up environment variables:
Create a .env file in the root directory and add the following:

bash
MONGODB_URL=mongodb://<username>:<password>@<host>:<port>/<database>
PORT=5000
accessKeyId=<your-access-key-id>
secretAccessKey=<your-secret-access-key>
bucketname=<your-bucket-name>
AwsBaseUrl=<your-s3-base-url>


## Running Server

bash
npm start
```

# Usage

## Routes
The project provides the following main routes:

- /api/products: CRUD operations for products.
- /api-docs: for swagger docs.

# API Documentation

## Overview
The API provides endpoints for managing products, users, orders, and file uploads.

## Endpoints

### /api/products

- *GET /api/products*: Retrieve all products.
- *GET /api/products/:id*: Retrieve a specific product by ID.
- *POST /api/products/create*: Create a new product.
- *PUT /api/products/:id*: Update an existing product.
- *DELETE /api/products/:id*: Delete a product by ID.

## postman collection :
[eComm.postman_collection.json](https://github.com/navinujuri/eComm-Assignment/files/15367591/eComm.postman_collection.json)


For detailed request and response formats, refer to the Swagger documentation available at /api-docs.

## screenShots :




## License

Mention the license under which the project is distributed. For example, MIT License.