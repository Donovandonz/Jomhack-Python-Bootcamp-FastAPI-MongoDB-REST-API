# Jomhack-Python-Bootcamp-FastAPI-MongoDB-REST-API
☁️ FastAPI + MongoDB REST API

A production-ready REST API built with FastAPI and MongoDB Atlas. Full CRUD operations for managing users and posts with automatic Swagger documentation.

---

## 🚀 Features

- **Full CRUD Operations** - Create, Read, Update, Delete users and posts
- **MongoDB Atlas** - Cloud NoSQL database (always available)
- **Automatic API Docs** - Interactive Swagger UI at `/docs`
- **Data Validation** - Pydantic models with email validation
- **Production Ready** - Easy to deploy (Render, Railway, Heroku)

## 📋 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/users` | Create a new user |
| GET | `/users` | Get all users |
| GET | `/users/{id}` | Get a specific user |
| PUT | `/users/{id}` | Update a user |
| DELETE | `/users/{id}` | Delete a user |
| POST | `/posts` | Create a new post |
| GET | `/users/{id}/posts` | Get all posts by a user |
| PUT | `/posts/{id}` | Update a post |
| DELETE | `/posts/{id}` | Delete a post |

## 🛠️ Tech Stack

- **FastAPI** - Modern Python web framework
- **MongoDB Atlas** - Cloud NoSQL database
- **PyMongo** - MongoDB driver for Python
- **Pydantic** - Data validation
- **Uvicorn** - ASGI server

---

## 📦 Installation
```
pip install -r requirements.txt
```

---

## 🚀 What is FastAPI? A Simple Explanation:

- FastAPI is a modern web framework for building APIs (Application Programming Interfaces) with Python. It's like a translator between different software applications.

- Just like a waiter takes your order, brings it to the kitchen, and delivers your food – FastAPI takes HTTP requests, talks to your database, and returns JSON responses.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph Clients["📱 CLIENTS"]
        direction TB
        W[🌐 Website]
        M[📱 Mobile]
        D[💻 Desktop]
    end

    API[🚀 FastAPI<br/>exe18.py]

    DB[(🍃 MongoDB Atlas)]

    W --> API
    M --> API
    D --> API
    API --> DB

    style Clients fill:#1a1a2e,color:#fff
    style W fill:#61DAFB,color:#000
    style M fill:#000,color:#fff
    style D fill:#2C3E50,color:#fff
    style API fill:#47A248,color:#fff
    style DB fill:#00BFFF,color:#fff
```

---

<img width="1532" height="702" alt="Screenshot 2026-06-12 125223" src="https://github.com/user-attachments/assets/1cfac4e8-c47d-4f6b-bf47-b6d82a28078f" />



