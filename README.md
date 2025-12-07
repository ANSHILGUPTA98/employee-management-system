# Employee Management System

## Overview
This is a full-stack Employee Management System built with React, Express, and MySQL.

## Features
- **Authentication**: Login and Register (toggle between Employee and Employer roles).
- **Employer Dashboard**:
    - Create new tasks with title, description, and timeline.
    - View all created tasks and their real-time status.
    - See which employee has accepted a task.
- **Employee Dashboard**:
    - View "Available" tasks (pool of unassigned tasks).
    - Accept a task.
    - Update task status to "Completed" or "Failed".
    - View "My Tasks".

## Setup Instructions

### Prerequisites
- Node.js installed.
- MySQL installed and running.
- MySQL Root Password set in `server/.env`.

### Database
The database `employee_management` and tables are automatically created by `server/setup_db.js`.

### Running the Application

1.  **Backend**:
    ```bash
    cd server
    npm start
    ```
    Runs on http://localhost:5000

2.  **Frontend**:
    ```bash
    cd client
    npm start
    ```
    Runs on http://localhost:3000

## Usage Guide
1.  **Register Users**:
    - Go to http://localhost:3000/login
    - Click "Switch to Register".
    - Register a user with role **Employer** (e.g., `boss`).
    - Register a user with role **Employee** (e.g., `worker`).

2.  **Employer Flow**:
    - Login as `boss`.
    - Fill in the form to create a task (e.g., "Fix Navbar", "2025-12-31").
    - See it appear in the list with status `assigned`.

3.  **Employee Flow**:
    - Login as `worker`.
    - See the task in "Available Tasks".
    - Click "Accept Task". It moves to "My Tasks" with status `accepted`.
    - Click "Complete".

4.  **Verify**:
    - Login back as `boss`.
    - The task status will now show `completed`.
