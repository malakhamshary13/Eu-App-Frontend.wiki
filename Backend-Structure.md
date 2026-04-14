# Backend Structure

The backend is organized into modular components:

## core/
Contains core business logic and shared services.

## db/
Handles database models, queries, and connections.

## modules/
Feature-based logic:
- authentication
- meals
- workouts
- users

## worker/
Handles background tasks such as notifications or scheduled jobs.

## main.py
Entry point of the backend application.

## requirements.txt
Contains all Python dependencies.