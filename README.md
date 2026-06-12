# Jomhack-Python-Bootcamp-FastAPI-MongoDB-REST-API
☁️ FastAPI + MongoDB REST API

A production-ready REST API built with FastAPI and MongoDB Atlas. Full CRUD operations for managing users and posts with automatic Swagger documentation.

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
## 🏗️ Architecture

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=3000&pause=500&color=47A248&center=true&vCenter=true&width=700&lines=📱+Mobile+App+→+FastAPI+→+MongoDB+Atlas;🌐+Website+→+FastAPI+→+MongoDB+Atlas;💻+Desktop+App+→+FastAPI+→+MongoDB+Atlas" alt="Data Flow" />
</p>

```mermaid
flowchart LR
    A[🌐 Website] -->|HTTP| B[🚀 FastAPI<br/>exe18.py]
    C[📱 Mobile] -->|HTTP| B
    D[💻 Desktop] -->|HTTP| B
    B -->|CRUD| E[(🍃 MongoDB Atlas)]
    E -->|JSON| B
    B -->|JSON| A
    B -->|JSON| C
    B -->|JSON| D

    style A fill:#61DAFB,color:#000
    style C fill:#000,color:#fff
    style D fill:#2C3E50,color:#fff
    style B fill:#47A248,color:#fff
    style E fill:#00BFFF,color:#fff
