# 🔐 MERN Authentication System (Login & Sign Up with JWT & Redux)

A complete **authentication system** built with the **MERN stack (MongoDB, Express, React, Node.js)** and **Redux** for state management. This project demonstrates secure login and signup functionality using **JWT authentication** without relying on local storage.
<img width="1867" height="869" alt="Image" src="https://github.com/user-attachments/assets/17c84ed9-1f20-4beb-bd1c-0ab911c681bb" />
---

## 🚀 Features

* 🔑 **User Registration** with validation (unique email & encrypted password).
* 🔓 **User Login** with JWT authentication.
* 🛡️ **Secure authentication** without storing tokens in local storage.
* 🌍 **Frontend** built with React and Redux for state management.
* 📦 **Backend** powered by Node.js, Express, and MongoDB.
* 🎯 **Scalable and modular structure** for production-ready apps.

---

## 🛠️ Tech Stack

* **Frontend**: React, Redux
* **Backend**: Node.js, Express.js
* **Database**: MongoDB (Mongoose)
* **Authentication**: JWT (JSON Web Token), bcrypt for password hashing
* **Tools**: Postman (for testing)

---

## ⚡ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/abdul-hannan-SE/login-signup-google-jwt-redux-mern.git
cd login-signup-google-jwt-redux-mern
```

### 2. Install dependencies

For backend:

```bash
cd server
npm install
```

For frontend:

```bash
cd client
npm install
```

### 3. Configure environment variables

Create a `.env` file in the `server` directory and add:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000
```

### 4. Run the project

For backend:

```bash
cd server
npm start
```

For frontend:

```bash
cd client
npm start
```

The server runs at: `http://localhost:5000`
The client runs at: `http://localhost:3000`

---

## 📌 API Endpoints

### 🔑 Register User

```http
POST /api/auth/register
```

**Body (JSON):**

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "yourpassword"
}
```

### 🔓 Login User

```http
POST /api/auth/login
```

**Body (JSON):**

```json
{
  "email": "john@example.com",
  "password": "yourpassword"
}
```

Response returns a **JWT token**.

---

## 📂 Project Structure

```
login-signup-google-jwt-redux-mern/
│
├── client/          # React + Redux frontend
├── server/          # Node.js + Express backend
│   ├── models/      # Mongoose models
│   ├── routes/      # API routes
│   ├── controllers/ # Business logic
│   ├── middleware/  # JWT authentication middleware
│   └── server.js    # Entry point
└── README.md
```

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -m "Add new feature"`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Open a Pull Request

---

## 👤 Author

**Abdul Hannan**

* GitHub: [@abdul-hannan-SE](https://github.com/abdul-hannan-SE)
* Email: [contact.hannan1000@gmail.com](mailto:contact.hannan1000@gmail.com)
