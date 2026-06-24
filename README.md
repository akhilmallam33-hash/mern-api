# RESTful API with Node.js, Express, and MongoDB

## Overview

This project is a RESTful API built using Node.js, Express.js, and MongoDB. The API provides complete CRUD (Create, Read, Update, Delete) operations for managing tasks. MongoDB is used as the database and Mongoose is used for schema modeling and validation.

## Features

* Create a new task
* Get all tasks
* Get a task by ID
* Update an existing task
* Delete a task
* MongoDB integration using Mongoose
* Request logging
* Error handling middleware
* Environment variable configuration

## Tech Stack

* Node.js
* Express.js
* MongoDB
* Mongoose
* dotenv
* cors
* nodemon

## Project Structure

```text
mern-api/
│
├── controllers/
│   └── taskController.js
│
├── models/
│   └── Task.js
│
├── routes/
│   └── taskRoutes.js
│
├── middleware/
│   └── errorHandler.js
│
├── config/
│   └── db.js
│
├── server.js
├── package.json
├── .env
├── .env.example
└── README.md
```

## Installation

Clone the repository:

```bash
git clone <repository-url>
cd mern-api
```

Install dependencies:

```bash
npm install
```

Create a `.env` file using `.env.example`.

Start the development server:

```bash
npm run dev
```

Start production server:

```bash
npm start
```

## Environment Variables

Create a `.env` file in the root directory:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/taskdb
```

## API Endpoints

### Get All Tasks

```http
GET /api/tasks
```

Response:

```json
[
  {
    "_id": "123",
    "title": "Learn Express",
    "completed": false
  }
]
```

### Get Single Task

```http
GET /api/tasks/:id
```

### Create Task

```http
POST /api/tasks
```

Request Body:

```json
{
  "title": "Build REST API",
  "completed": false
}
```

### Update Task

```http
PUT /api/tasks/:id
```

Request Body:

```json
{
  "title": "Updated Task",
  "completed": true
}
```

### Delete Task

```http
DELETE /api/tasks/:id
```

## Validation

The Task schema includes:

* Title is required
* Title must be a string
* Completed defaults to false

Example Mongoose schema:

```javascript
const taskSchema = new mongoose.Schema({
  title: {
    type: String,
    required: true,
    trim: true,
  },
  completed: {
    type: Boolean,
    default: false,
  },
});
```

## Error Handling

The application includes centralized error handling middleware that:

* Handles invalid MongoDB IDs
* Handles validation errors
* Returns appropriate HTTP status codes
* Provides meaningful error messages

## Logging

Basic request logging is implemented to track:

* HTTP Method
* Request URL
* Timestamp

Example:

```text
GET /api/tasks - 2026-06-24T10:00:00Z
POST /api/tasks - 2026-06-24T10:05:00Z
```

## Testing with Postman

Example requests included:

1. Create Task
2. Get All Tasks
3. Get Task By ID
4. Update Task
5. Delete Task

Import the provided Postman Collection and test all endpoints.

## Sample .env.example

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
```

## Future Improvements

* JWT Authentication
* User Management
* Pagination
* Search and Filtering
* Unit Testing

## Author

Sandeep

## License

This project is created for educational and learning purposes.
