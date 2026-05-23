# Node.js Docker CRUD App

A simple CRUD API using:
- Node.js
- Express
- MongoDB
- Docker

## Run Project

```bash
docker compose up --build
```

# API Endpoints

Base URL:

```bash
http://localhost:5000
```

---

## 1. Create User

Create a new user.

### Endpoint

```http
POST /api/users
```

### Request Body

```json
{
  "name": "Mahesh",
  "email": "mahesh@example.com"
}
```

### Success Response

```json
{
  "_id": "6650123456789abcdef1234",
  "name": "Mahesh",
  "email": "mahesh@example.com",
  "createdAt": "2026-05-23T10:00:00.000Z",
  "updatedAt": "2026-05-23T10:00:00.000Z"
}
```

---

## 2. Get All Users

Fetch all users.

### Endpoint

```http
GET /api/users
```

### Success Response

```json
[
  {
    "_id": "6650123456789abcdef1234",
    "name": "Mahesh",
    "email": "mahesh@example.com"
  }
]
```

---

## 3. Get User By ID

Fetch a single user by ID.

### Endpoint

```http
GET /api/users/:id
```

### Example

```http
GET /api/users/6650123456789abcdef1234
```

---

## 4. Update User

Update an existing user.

### Endpoint

```http
PUT /api/users/:id
```

### Request Body

```json
{
  "name": "Updated Name",
  "email": "updated@example.com"
}
```

### Example

```http
PUT /api/users/6650123456789abcdef1234
```

---

## 5. Delete User

Delete a user by ID.

### Endpoint

```http
DELETE /api/users/:id
```

### Example

```http
DELETE /api/users/6650123456789abcdef1234
```

### Success Response

```json
{
  "message": "User deleted"
}
```

