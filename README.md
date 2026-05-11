# Smart Task Management System

A web-based task management application developed using Flask and PostgreSQL that enables users to manage daily tasks efficiently with real-time updates and analytical insights.

The system combines backend development, database integration, authentication, analytics, and WebSocket communication into a single interactive platform.

---

## Project Features

- User Registration and Login Authentication
- Create, View, and Delete Tasks
- PostgreSQL Database Integration
- Real-Time Notifications using WebSockets
- Task Analytics Dashboard
- Completion Percentage Calculation
- Priority and Status Management
- Dynamic Client-Server Communication

---

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Core Programming Language |
| Flask | Backend Framework |
| PostgreSQL | Relational Database |
| Flask-SQLAlchemy | Database ORM |
| Flask-Login | User Authentication |
| Flask-SocketIO | Real-Time Communication |
| Pandas | Data Analysis |
| NumPy | Numerical Computation |
| HTML/CSS | Frontend Development |

---

## System Workflow

1. Users register and log into the application.
2. Tasks are created with details such as title, description, priority, and status.
3. Task data is stored in PostgreSQL.
4. The dashboard dynamically displays:
   - Total Tasks
   - Completed Tasks
   - Pending Tasks
   - Completion Percentage
5. WebSocket communication enables instant notifications whenever a new task is added without refreshing the page.

A civilization advanced enough for real-time notifications, yet still unable to remember assignments without software assistance.

---

## WebSocket Implementation

The project uses Flask-SocketIO to establish continuous two-way communication between the client and server.

### Implemented Functionality
- Live task update notifications
- Instant client-side alerts when new tasks are added

This allows users connected to the system to receive updates in real time.

---

## Database Design

### User Table
Stores:
- User ID
- Username
- Password

### Task Table
Stores:
- Task ID
- Title
- Description
- Priority
- Status
- Created Date

---

## Installation and Setup

### Install Required Libraries

```bash
pip install flask flask_sqlalchemy flask_login flask_socketio psycopg2 pandas numpy