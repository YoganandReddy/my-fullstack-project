
# 📝 MyDiary - Full Stack Diary Application

MyDiary is a simple full-stack diary application that allows users to **register**, **log in securely**, and **post diary entries**. It's built with a clean **HTML/CSS/JS frontend**, a **Node.js + Express backend**, and **MySQL** as the database.

---

## 📌 Project Overview

- Users can create accounts and log in
- All passwords are securely hashed using `bcrypt`
- Each user can create and view their own diary entries
- Posts are stored and retrieved using a MySQL database

---

## 🧱 Tech Stack

| Layer     | Technology              |
|-----------|-------------------------|
| Frontend  | HTML, CSS, JavaScript   |
| Backend   | Node.js, Express.js     |
| Database  | MySQL                   |
| Security  | bcrypt (password hashing) |
| Tools     | CORS, body-parser       |

---

## 📁 Folder Structure

```
MyDiary/
├── frontend/           # HTML, CSS, JS files
│   └── index.html      # Main frontend UI
├── backend/            # Node.js Express server
│   ├── index.js        # Main server file
│   └── database.js     # MySQL connection logic
└── mydiary.sql         # MySQL database schema and seed data
```

---

## 🧩 Database Design

### `Users` Table

| Column         | Type         | Description             |
|----------------|--------------|-------------------------|
| ID             | INT (PK)     | Auto-increment user ID  |
| EmailID        | VARCHAR(50)  | Unique email            |
| HashedPassword | VARCHAR(100) | bcrypt-hashed password  |

### `Posts` Table

| Column          | Type          | Description                 |
|------------------|---------------|-----------------------------|
| ID               | INT (PK)      | Auto-increment post ID      |
| UserID           | INT (FK)      | Foreign key from Users table|
| postTitle        | VARCHAR(100)  | Title of the diary entry    |
| postDescription  | TEXT          | Body/content of the post    |

---

## 🔧 Setup Instructions

### 📦 1. Clone the Repository

```bash
git clone https://github.com/your-username/mydiary.git
cd mydiary
```

---

### 🛢️ 2. Setup the Database (MySQL)

1. Open your MySQL client (Workbench, CLI, etc.)
2. Import the SQL file:

```bash
mysql -u root -p < mydiary.sql
```

This will:
- Create the `mydiary` database
- Create `users` and `posts` tables
- Insert sample data

---

### 🖥️ 3. Run the Backend Server

```bash
cd backend
npm install
node index.js
```

> The server will start on `http://localhost:3000`

---

### 🌐 4. Open the Frontend

Open `frontend/index.html` in your browser.

> Ensure CORS is enabled on the backend so frontend requests work locally.

---

## 📬 API Endpoints

| Method | Endpoint         | Description                  |
|--------|------------------|------------------------------|
| POST   | `/registerUser`  | Register a new user          |
| POST   | `/userLogin`     | Authenticate login           |
| POST   | `/newPost`       | Add a diary entry            |
| GET    | `/getMyPosts`    | Get diary posts for a user   |

---

## 🔐 Security Notes

- Passwords are hashed using bcrypt before storage
- For production use, consider adding JWT auth and input validation
- Protect against SQL injection by using parameterized queries

---

## ✨ Features to Add (Future Scope)

- Edit and delete diary entries
- Pagination and filtering
- JWT-based authentication
- Responsive mobile layout

---

## 🧑‍💻 Author

**Vemireddy Yoganand Reddy**  
📍 From Giddalur, India — Currently in Glassboro, NJ  
💼 Full Stack Developer | Java & JS Enthusiast

---

## 📝 License

This project is open-source and free to use.
