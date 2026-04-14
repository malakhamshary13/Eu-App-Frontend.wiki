# API Contracts

This document defines the official communication contract between the frontend and backend systems.

All developers MUST follow this document. Any changes must be reviewed and approved by both frontend and backend owners before implementation.

---

# General Rules

- The frontend must NOT assume any API response fields that are not defined here.
- The backend MUST NOT change response structures without updating this document.
- Any breaking change requires team discussion and version update.
- All endpoints must follow consistent naming and response formats.
- Null safety must be handled by the backend (avoid undefined values).

---

# Base Configuration

## Base URL
Development:

http://localhost:8000


Production:

https://api.your-domain.com


---

# Authentication APIs

## POST /auth/register

### Request
```json
{
  "name": "string",
  "email": "string",
  "password": "string"
}
Response
{
  "message": "User created successfully",
  "user": {
    "id": "string",
    "name": "string",
    "email": "string"
  }
}
POST /auth/login
Request
{
  "email": "string",
  "password": "string"
}
Response
{
  "token": "string",
  "user": {
    "id": "string",
    "name": "string",
    "email": "string"
  }
}
User Profile APIs
GET /users/profile
Response
{
  "id": "string",
  "name": "string",
  "email": "string",
  "fitnessLevel": "beginner | intermediate | advanced",
  "age": number,
  "weight": number
}
PUT /users/profile
Request
{
  "name": "string",
  "fitnessLevel": "beginner | intermediate | advanced",
  "age": number,
  "weight": number
}
Response
{
  "message": "Profile updated successfully"
}
Meals APIs
GET /meals
Response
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
POST /meals
Request
{
  "name": "string",
  "calories": number,
  "protein": number,
  "carbs": number,
  "fat": number
}
Response
{
  "message": "Meal created successfully",
  "mealId": "string"
}
Workouts APIs
GET /workouts
Response
[
  {
    "id": "string",
    "name": "string",
    "difficulty": "beginner | intermediate | advanced",
    "duration": number
  }
]
POST /workouts
Request
{
  "name": "string",
  "difficulty": "beginner | intermediate | advanced",
  "duration": number
}
Response
{
  "message": "Workout created successfully",
  "workoutId": "string"
}



Error Response Format (STANDARD)

All errors must follow this format:

{
  "error": "string",
  "message": "string",
  "statusCode": number
}

Example:

{
  "error": "Unauthorized",
  "message": "Invalid token",
  "statusCode": 401
}
Versioning Rules
All breaking changes require version updates
Current version: v1
If API changes significantly → v2 must be created
Change Management Rules

Before changing any endpoint:

Update this document first
Notify frontend team
Update backend implementation
Ensure backward compatibility if possible
Summary

This API contract ensures:

Consistent communication between frontend and backend
No integration mismatches
Predictable development workflow
Easier testing and debugging