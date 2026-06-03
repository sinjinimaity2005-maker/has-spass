# 🔐 Authentication Manager

A simple full-stack Authentication Manager built using **Node.js**, **Express.js**, **SQLite**, **HTML**, **CSS**, and **JavaScript**.

This project demonstrates how frontend and backend applications communicate using REST APIs while storing user credentials in a SQLite database.

---

## 🚀 Features

- User Registration
- User Login
- SQLite Database Integration
- REST API using Express.js
- Frontend-Backend Communication using Fetch API
- Lightweight and Beginner Friendly
- Responsive UI

---

## 🛠 Tech Stack

### Frontend
- HTML5
- CSS3
- JavaScript (ES6)

### Backend
- Node.js
- Express.js

### Database
- SQLite3

---

## 📂 Project Structure

```txt
auth-app/
│
├── server.js
├── users.db
│
└── public/
    ├── index.html
    ├── script.js
    └── style.css
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/your-username/auth-app.git
```

### Move into Project

```bash
cd auth-app
```

### Install Dependencies

```bash
npm install
```

### Start Server

```bash
node server.js
```

### Open Browser

```txt
http://localhost:3000
```

---

## 📊 System Architecture

```txt
+------------+
|   Browser  |
+------------+
      |
      | Fetch API
      ▼
+------------+
| Express.js |
|  Backend   |
+------------+
      |
      | SQL Queries
      ▼
+------------+
|  SQLite DB |
+------------+
```

---

## 🔄 Authentication Flow

```txt
User
 │
 │ Register/Login
 ▼
Frontend (HTML/CSS/JS)
 │
 │ HTTP Request
 ▼
Express Server
 │
 │ SQL Query
 ▼
SQLite Database
 │
 ▼
Response Sent Back
 │
 ▼
User Receives Result
```

---

## 📈 Request Flow Diagram

```mermaid
graph TD

A[User] --> B[Frontend]
B --> C[Express Server]
C --> D[SQLite Database]
D --> C
C --> B
B --> A
```

---

## 🗄 Database Schema

### Users Table

| Column | Type |
|----------|----------|
| id | INTEGER |
| username | TEXT |
| password | TEXT |

---

## API Endpoints

### Register User

```http
POST /register
```

Request:

```json
{
  "username": "john",
  "password": "1234"
}
```

Response:

```txt
Registration Successful
```

---

### Login User

```http
POST /login
```

Request:

```json
{
  "username": "john",
  "password": "1234"
}
```

Response:

```txt
Login Successful
```

---

## Example Database

| id | username | password |
|----|----------|----------|
| 1 | admin | admin123 |
| 2 | john | 1234 |

---

## Future Improvements

- Password Hashing using bcrypt
- JWT Authentication
- Session Management
- Forgot Password
- Email Verification
- User Dashboard
- Role Based Access Control
- Profile Management

---

## Learning Outcomes

This project helped in understanding:

- REST APIs
- CRUD Operations
- Backend Development
- Database Integration
- Authentication Basics
- Client-Server Architecture
- Full Stack Development

---

## Author

**Sinjini Maity**

B.Tech CSE (IoT)
Institute of Engineering & Management

GitHub:
https://github.com/sinjini-maity

LinkedIn:
https://www.linkedin.com/in/sinjini-maity-4167943a8

---
⭐ If you found this project useful, consider giving it a star.
