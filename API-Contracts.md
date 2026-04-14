# API Contracts

This document defines the fixed communication rules between frontend and backend.

All developers MUST follow these contracts. Any change must be agreed by both frontend and backend leads.

---

# Base URL
https://api-dev.example.com

---

# Authentication

## POST /auth/login

Request:
```json
{
  "email": "string",
  "password": "string"
}

Response:

{
  "token": "string",
  "user": {
    "id": "string",
    "name": "string"
  }
}