# API Contracts

This document defines the official communication contract between frontend and backend.

All developers MUST follow this document exactly. Any changes must be approved by the team lead and updated here first.

---

# Base URLs

Development:
http://localhost:8000

Production:
https://api.your-domain.com

---

# Authentication

## POST /auth/register

### Request
{
  "name": "string",
  "email": "string",
  "password": "string"
}

### Response
{
  "message": "User created successfully",
  "user": {
    "id": "string",
    "name": "string",
    "email": "string"
  }
}

---

## POST /auth/login

### Request
{
  "email": "string",
  "password": "string"
}

### Response
{
  "token": "string",
  "user": {
    "id": "string",
    "name": "string",
    "email": "string"
  }
}

---

# Workouts

## GET /workouts

### Response
[
  {
    "id": "string",
    "name": "string",
    "difficulty": "beginner | intermediate | advanced",
    "duration": number
  }
]

---

# Meals

## GET /meals

### Response
[
  {
    "id": "string",
    "name": "string",
    "calories": number,
    "protein": number,
    "carbs": number,
    "fat": number
  }
]

---

# Rules

- API response structures must NEVER change without updating this document
- Frontend must not assume missing fields
- Backend must ensure consistent data format
- All enums must be respected (e.g. difficulty levels)