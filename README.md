# Task Management System

A full-stack task management application with user authentication and complete CRUD operations.

## Features

### Backend (Node.js + TypeScript)
- ✅ JWT Authentication (Access + Refresh Tokens)
- ✅ User Registration & Login
- ✅ Password Hashing with bcrypt
- ✅ Task CRUD Operations
- ✅ Pagination, Filtering & Search
- ✅ Prisma ORM with PostgreSQL
- ✅ Input Validation with Zod
- ✅ Proper Error Handling

### Frontend (Next.js + TypeScript)
- ✅ Responsive Design
- ✅ Login & Registration Pages
- ✅ Task Dashboard
- ✅ Create, Edit, Delete Tasks
- ✅ Toggle Task Status
- ✅ Filter by Status
- ✅ Search by Title
- ✅ Toast Notifications
- ✅ Automatic Token Refresh

## Tech Stack

**Backend:**
- Node.js
- TypeScript
- Express
- Prisma ORM
- PostgreSQL
- JWT
- bcrypt
- Zod

**Frontend:**
- Next.js 14 (App Router)
- TypeScript
- React
- Axios
- React Hot Toast

## Prerequisites

- Node.js 18+ 
- PostgreSQL database
- npm or yarn

## Setup Instructions

### 1. Database Setup

Create a PostgreSQL database:
```sql
CREATE DATABASE taskmanagement;
```

### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Copy environment file
copy .env.example .env

# Edit .env and update DATABASE_URL with your PostgreSQL credentials
# DATABASE_URL="postgresql://username:password@localhost:5432/taskmanagement?schema=public"

# Generate Prisma Client
npm run prisma:generate

# Run database migrations
npm run prisma:migrate

# Start development server
npm run dev
```

Backend will run on http://localhost:5000

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Copy environment file (optional, defaults to localhost:5000)
copy .env.local.example .env.local

# Start development server
npm run dev
```

Frontend will run on http://localhost:3000

## API Endpoints

### Authentication
- `POST /auth/register` - Register new user
- `POST /auth/login` - Login user
- `POST /auth/refresh` - Refresh access token
- `POST /auth/logout` - Logout user

### Tasks (Protected)
- `GET /tasks` - Get all tasks (with pagination, filtering, search)
  - Query params: `page`, `limit`, `status`, `search`
- `POST /tasks` - Create new task
- `GET /tasks/:id` - Get single task
- `PATCH /tasks/:id` - Update task
- `DELETE /tasks/:id` - Delete task
- `POST /tasks/:id/toggle` - Toggle task status

## Usage

1. Register a new account at http://localhost:3000/register
2. Login with your credentials
3. Create, edit, delete, and manage your tasks
4. Use filters and search to find specific tasks
5. Toggle task status between pending/in-progress/completed

## Project Structure

```
backend/
├── prisma/
│   └── schema.prisma
├── src/
│   ├── controllers/
│   │   ├── authController.ts
│   │   └── taskController.ts
│   ├── middleware/
│   │   └── auth.ts
│   ├── routes/
│   │   ├── authRoutes.ts
│   │   └── taskRoutes.ts
│   ├── utils/
│   │   ├── jwt.ts
│   │   └── prisma.ts
│   └── index.ts
└── package.json

frontend/
├── app/
│   ├── dashboard/
│   │   └── page.tsx
│   ├── login/
│   │   └── page.tsx
│   ├── register/
│   │   └── page.tsx
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── lib/
│   └── api.ts
└── package.json
```

## Security Features

- Passwords hashed with bcrypt (10 rounds)
- JWT access tokens (15 min expiry)
- JWT refresh tokens (7 day expiry)
- Automatic token refresh on expiry
- Protected API routes
- CORS configuration
- Input validation

## Development

### Backend
```bash
npm run dev     # Start with hot reload
npm run build   # Build for production
npm start       # Run production build
```

### Frontend
```bash
npm run dev     # Start development server
npm run build   # Build for production
npm start       # Run production build
```

## License

MIT
