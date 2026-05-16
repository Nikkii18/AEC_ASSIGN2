# Authentication & Authorization System

A secure backend implementation for a learning platform using Node.js, Express.js, MongoDB, JWT, and bcrypt.

## Features
- User registration with unique email and password hashing
- User login with JWT token generation
- Protected routes requiring authentication
- Role-based authorization for `admin` and `student`
- Admin-only endpoints for viewing and deleting users
- Students can view and update their own profile only

## Setup
1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy `.env.example` to `.env` and customize it:
   ```bash
   copy .env.example .env
   ```
3. Start the server:
   ```bash
   npm run dev
   ```

## Frontend

The app serves a simple frontend from the same server.
Open `http://localhost:5000` after starting the backend to use the UI.

## API Endpoints

### Auth
- `POST /api/auth/register`
  - Body: `{ "name": "Alice", "email": "alice@example.com", "password": "P@ssw0rd" }`
  - Registers a new student user and returns a JWT token.

- `POST /api/auth/login`
  - Body: `{ "email": "alice@example.com", "password": "P@ssw0rd" }`
  - Returns `{ "token": "..." }`

### Users
- `GET /api/users/me`
  - Requires auth
  - Returns currently authenticated user profile

- `PUT /api/users/me`
  - Requires auth
  - Body: `{ "name": "New Name", "password": "NewPassword" }`
  - Updates only the current user

- `GET /api/users/:id`
  - Requires auth
  - Admins can access any user, students can access only their own record

- `GET /api/users`
  - Requires `admin`
  - Returns list of all users

- `DELETE /api/users/:id`
  - Requires `admin`
  - Deletes any user by ID

## Sample Requests

### Register
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H 'Content-Type: application/json' \
  -d '{"name":"Alice","email":"alice@example.com","password":"MySecret123"}'
```

### Login
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"alice@example.com","password":"MySecret123"}'
```

### Protected request
```bash
curl http://localhost:5000/api/users/me \
  -H 'Authorization: Bearer YOUR_TOKEN_HERE'
```

## Notes
- Passwords are hashed with `bcrypt` before storage.
- JWT tokens are required for all protected routes.
- Role-based authorization enforces admin and student permissions.
