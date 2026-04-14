# System Architecture

The system is divided into two main repositories:

## Frontend
- Built with modern UI framework (React or similar)
- Handles user interface and interactions
- Communicates with backend via API

## Backend
- Modular architecture:
  - core → business logic
  - db → database layer
  - modules → features (auth, meals, workouts)
  - worker → background tasks

## Communication
Frontend communicates with backend using REST APIs.