# Node.js Todo API

A robust RESTful API for managing Todo items, built with Node.js and Express. This project features a clean architecture, request validation, rate limiting, and uses a mock database for rapid development.

---

## 🚀 Features

- **Full CRUD Operations**: Create, Read, Update, and Delete todo items.
- **Search & Filter**: Filter todos by title or completion status.
- **Pagination/Limit**: Limit the number of returned results via query parameters.
- **Request Validation**: Strict validation for creating and updating todos.
- **Rate Limiting**: Protection against abuse using `express-rate-limit`.
- **Global Error Handling**: Consistent API responses for errors and 404s.
- **Mock Database**: Uses `json-server` as a lightweight backend.

---

## 🛠️ Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **HTTP Client**: Axios (for communicating with the mock DB)
- **Database**: JSON-Server (Mock REST API)
- **Utilities**: `uuid` for unique IDs, `dotenv` for configuration.

---

## 📂 Project Structure

```text
todoNODEJS/
├── src/
│   ├── config/         # Environment variables & constants
│   ├── controllers/    # Request handling logic
│   ├── middlewares/    # Custom middlewares (logger, async handler, etc.)
│   ├── routes/         # Express route definitions
│   ├── utils/          # Helper functions (apiResponse, validator)
├── .env                # Configuration file
├── db.json             # Mock database source
├── index.js            # Entry point
└── package.json        # Dependencies & scripts
```

---

## 🚦 Getting Started

### 1. Prerequisites

- Node.js (v14 or higher)
- npm (Node Package Manager)

### 2. Installation

```bash
# Navigate to the project directory
cd todoNODEJS

# Install dependencies
npm install
```

### 3. Configuration

Create a `.env` file in the `todoNODEJS` directory (or edit the existing one):

```env
PORT=5500
HOST=localhost
TODO_API_URL=http://localhost:2000/todos
```

### 4. Running the Project

You need to run two processes:

**A. Start the Mock Database:**

```bash
npm run json-server
```

_This starts the database on port 2000._

**B. Start the API Server:**

```bash
npm run dev
```

_This starts the Express server on port 5500 (using nodemon)._

---

## 📖 API Documentation

The base URL for all endpoints is `http://localhost:5500/todos`.

<details>
<summary><b>1. Get All Todos (with optional Search/Limit)</b></summary>

- **Method**: `GET`
- **URL**: `/`
- **Query Params**:
  - `search` (optional): Filter by title or completion status (e.g., `?search=buy`)
  - `limit` (optional): Limit the number of results (e.g., `?limit=5`)
- **Response**: `200 OK`
  ```json
  {
    "success": true,
    "message": "Todos fetched successfully",
    "data": [...]
  }
  ```
  </details>

<details>
<summary><b>2. Get Todo by ID</b></summary>

- **Method**: `GET`
- **URL**: `/:todoId`
- **Response**: `200 OK`
- **Error Response**: `404 Not Found` (if ID doesn't exist)
</details>

<details>
<summary><b>3. Create a New Todo</b></summary>

- **Method**: `POST`
- **URL**: `/`
- **Body** (application/json):
  ```json
  {
    "title": "String (4-30 chars)",
    "completed": "Boolean"
  }
  ```
- **Response**: `201 Created`
</details>

<details>
<summary><b>4. Update a Todo</b></summary>

- **Method**: `PUT`
- **URL**: `/:id`
- **Body**: Any field you wish to update (`title`, `completed`).
- **Response**: `200 OK`
</details>

<details>
<summary><b>5. Delete a Todo</b></summary>

- **Method**: `DELETE`
- **URL**: `/:id`
- **Response**: `200 OK`
</details>

---

## 🧩 Core Functions & Logic

<details>
<summary><b>Request Validation</b></summary>

The API uses a custom validator in `src/utils/validator.js` to ensure data integrity. For POST requests:

- `title`: Required, string, 4-30 characters.
- `completed`: Required, boolean.
</details>

<details>
<summary><b>Rate Limiting</b></summary>

To prevent brute-force or DoS attacks, the `/todos` routes are protected:

- **Window**: 15 minutes.
- **Max Requests**: 100 per window per IP.
- _Configurable in `src/config/index.js`._
</details>

<details>
<summary><b>Standardized Responses</b></summary>

All responses follow a consistent format using `src/utils/apiResponse.js`:

- **Success**: `{ success: true, data: ..., message: ... }`
- **Error**: `{ success: false, message: ..., error: ... }`
</details>

---

## 📝 Note

To stop the mock database process if it gets stuck, you can use:
`kill -9 $(lsof -t -i :2000)` (on Unix/macOS) or stop the task in Windows Task Manager.
