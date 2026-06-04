# User Authentication REST API

This is a simple User Authentication REST API made using **Node.js**, **Express.js**, **MongoDB**, **Mongoose**, **JWT**, and **bcryptjs**. It is written in a beginner-friendly style for an internship assignment.

The project allows users to register, login, and access a protected profile route using a JWT token.

## Features

- Register a new user
- Login user with email and password
- Encrypt password using bcryptjs
- Generate JWT token after login
- Access protected profile route using token
- Handles missing fields, duplicate email, invalid login, invalid token, and unauthorized access

## Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- bcryptjs
- jsonwebtoken
- dotenv
- nodemon
- Postman

## Folder Structure

```text
User Authentication API,internship/
│
├── config/
│   └── db.js
│
├── controllers/
│   └── authController.js
│
├── middleware/
│   └── authMiddleware.js
│
├── models/
│   └── User.js
│
├── routes/
│   └── authRoutes.js
│
├── .env
├── .env.example
├── .gitignore
├── server.js
├── package.json
└── README.md
```

## Installation Steps

### 1. Open project folder

```bash
cd "User Authentication API,internship"
```

### 2. Install packages

```bash
npm install
```

Package commands used:

```bash
npm install express mongoose bcryptjs jsonwebtoken dotenv
npm install --save-dev nodemon
```

## Environment Variable Setup

Create a `.env` file in the root folder:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/user_auth_api
JWT_SECRET=my_internship_secret_key
```

If you use MongoDB Atlas, replace the `MONGO_URI` value with your Atlas connection string.

## Run the Server

```bash
npm start
```

For development:

```bash
npm run dev
```

Server will run at:

```text
http://localhost:5000
```

## User Model

| Field | Type | Required | Description |
|---|---|---|---|
| name | String | Yes | User full name |
| email | String | Yes | User email address |
| password | String | Yes | Encrypted password |
| createdAt | Date | No | Account creation date |

## API Endpoints

### 1. Register User

**Method:** `POST`  
**URL:** `http://localhost:5000/api/auth/register`

**Request Body:**

```json
{
  "name": "Nishant Kumar",
  "email": "nishant@example.com",
  "password": "123456"
}
```

**Success Response:**

```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "id": "665f1234567890abcdef1234",
    "name": "Nishant Kumar",
    "email": "nishant@example.com",
    "createdAt": "2026-06-04T08:00:00.000Z"
  }
}
```

**Missing Fields Response:**

```json
{
  "success": false,
  "message": "Please provide name, email and password"
}
```

**Duplicate Email Response:**

```json
{
  "success": false,
  "message": "Email is already registered"
}
```

### 2. Login User

**Method:** `POST`  
**URL:** `http://localhost:5000/api/auth/login`

**Request Body:**

```json
{
  "email": "nishant@example.com",
  "password": "123456"
}
```

**Success Response:**

```json
{
  "success": true,
  "message": "Login successful",
  "token": "jwt_token_here",
  "data": {
    "id": "665f1234567890abcdef1234",
    "name": "Nishant Kumar",
    "email": "nishant@example.com"
  }
}
```

**Invalid Email or Password Response:**

```json
{
  "success": false,
  "message": "Invalid email or password"
}
```

### 3. Access Protected Profile

**Method:** `GET`  
**URL:** `http://localhost:5000/api/auth/profile`

In Postman, go to the **Authorization** tab:

- Type: `Bearer Token`
- Token: paste the token received from login

Or manually add this header:

```text
Authorization: Bearer jwt_token_here
```

**Success Response:**

```json
{
  "success": true,
  "message": "Profile fetched successfully",
  "data": {
    "_id": "665f1234567890abcdef1234",
    "name": "Nishant Kumar",
    "email": "nishant@example.com",
    "createdAt": "2026-06-04T08:00:00.000Z"
  }
}
```

**Unauthorized Response:**

```json
{
  "success": false,
  "message": "Unauthorized access. Token is missing"
}
```

**Invalid Token Response:**

```json
{
  "success": false,
  "message": "Invalid or expired token"
}
```

## Postman Testing Instructions

Use this base URL:

```text
http://localhost:5000
```

| Request | Method | URL | Body/Header |
|---|---|---|---|
| Register User | POST | `/api/auth/register` | JSON body |
| Login User | POST | `/api/auth/login` | JSON body |
| Profile | GET | `/api/auth/profile` | Bearer token |

### Testing Flow

1. Start the server using `npm start`.
2. Send register request with name, email, and password.
3. Send login request with the same email and password.
4. Copy the JWT token from login response.
5. Send profile request with token in Authorization header.

## Notes

- Password is stored in encrypted form, not as plain text.
- JWT token is valid for `1d`.
- Protected route will not work without a valid token.
- Keep your real `JWT_SECRET` private in real projects.

## Author

Created as a simple internship assignment project.
