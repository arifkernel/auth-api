# User Authentication API

A RESTful authentication API built with Node.js, Express.js and MongoDB, featuring secure password hashing and JWT-based authentication.

## Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- bcrypt
- JSON Web Token (JWT)
- Postman

## Features

- User registration
- User login
- Password hashing using bcrypt
- JWT token generation and verification
- Protected profile endpoint
- Duplicate email prevention
- Input validation and error handling

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/auth/register | Register a new user |
| POST | /api/auth/login | Authenticate a user |
| GET | /api/auth/profile | Access protected profile |

## Installation

1. Run `npm install`.
2. Copy `.env.example` to `.env`.
3. Generate and configure a secure JWT secret.
4. Start MongoDB.
5. Run `node server.js`.

The server runs at http://localhost:5001.

## Authentication

Protected routes require a valid JWT token in the Authorization header using the Bearer Token format.

## Author

Arif Rahaman