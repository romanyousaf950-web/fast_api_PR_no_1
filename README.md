# User Management API

A REST API built using Python and FastAPI.

## About This Project
This project provides basic user management functionality with secure authentication.

## Features
- User Registration
- User Login
- Password Hashing
- JWT Authentication
- Protected API Routes
- Create, Read, Update and Delete Users (CRUD)
- SQLite Database
- Swagger API Documentation

## Technologies Used
- Python
- FastAPI
- SQLite
- PyJWT
- Argon2
- Git and GitHub

## Run Locally

Install dependencies:

```bash
pip install fastapi uvicorn python-dotenv "pwdlib[argon2]" PyJWT
```

Start the server:

```bash
py -3.14 -m uvicorn main:app --reload
```

Open API documentation:

http://127.0.0.1:8000/docs

## Developer
Python Backend Development Learner
