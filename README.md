# EduPilot

**Your Smart Campus Companion.**

EduPilot is a production-style full-stack Smart Campus Management Platform for students, faculty, and administrators. It includes a premium SaaS dashboard UI, JWT authentication, role-based access, MongoDB models, REST APIs, PWA support, seed data, and deployment guidance for Vercel, Render, and MongoDB Atlas.

## Tech Stack

Frontend:
- Next.js 15
- TypeScript
- Tailwind CSS
- Shadcn-style reusable UI components
- Framer Motion
- React Hook Form
- Zod
- React Query
- Axios

Backend:
- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- JWT Authentication
- Bcrypt
- Cloudinary
- Nodemailer
- Zod validation

Deployment:
- Frontend: Vercel
- Backend: Render
- Database: MongoDB Atlas

## Features

- Student, Faculty, and Admin dashboards
- Email login, registration, forgot/reset password, email verification, protected routes
- JWT authentication and role-based access
- Smart timetable with daily/weekly concepts, room, faculty, and live status
- QR-ready attendance model and analytics
- Assignment manager with uploads, deadlines, priority, progress, and late detection
- Smart notes with folders, tags, bookmarks, attachments, and search-ready structure
- Notice board with audience targeting, categories, pinned notices, and attachments
- Exams, results, hall ticket, CGPA, and performance analytics structure
- Library, fees, hostel, transport, placement, and events modules
- AI assistant endpoint placeholder for planner, chatbot, summarizer, assignment helper, and exam suggestions
- Real-time-ready notifications schema
- Responsive sidebar and mobile bottom navigation
- Dark/light mode, PWA manifest, offline service worker

## Folder Structure

```txt
EduPilot-Pro
├─ frontend
│  ├─ src/app
│  ├─ src/components
│  ├─ src/lib
│  └─ public
├─ backend
│  ├─ src/config
│  ├─ src/controllers
│  ├─ src/middleware
│  ├─ src/models
│  ├─ src/routes
│  ├─ src/services
│  ├─ src/validators
│  └─ src/seed
└─ README.md
```

## Local Setup

1. Install dependencies:

```bash
npm install
```

2. Create backend environment file:

```bash
cp backend/.env.example backend/.env
```

3. Create frontend environment file:

```bash
cp frontend/.env.example frontend/.env.local
```

4. Add your MongoDB Atlas connection string and secrets:

```env
MONGODB_URI=mongodb+srv://USER:PASSWORD@cluster.mongodb.net/edupilot
JWT_SECRET=use-a-long-random-secret-at-least-24-characters
CLIENT_URL=http://localhost:3000
SERVER_URL=http://localhost:5000
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

5. Seed demo data:

```bash
npm run seed
```

6. Run backend:

```bash
npm run dev:backend
```

7. Run frontend in another terminal:

```bash
npm run dev:frontend
```

Frontend runs on `http://localhost:3000`.
Backend runs on `http://localhost:5000`.

## Demo Accounts

After seeding:

```txt
Student: student@edupilot.app / Student@12345
Faculty: faculty@edupilot.app / Faculty@12345
Admin: admin@edupilot.app / Admin@12345
```

The frontend also includes graceful demo fallback buttons if the backend is not running.

## Main API Routes

```txt
POST   /api/auth/register
POST   /api/auth/login
GET    /api/auth/me
POST   /api/auth/forgot-password
POST   /api/auth/reset-password
POST   /api/auth/verify-email
GET    /api/dashboard
GET    /api/assignments
POST   /api/assignments
POST   /api/assignments/:id/submit
GET    /api/notes
POST   /api/notes
GET    /api/notices
POST   /api/notices
GET    /api/events
POST   /api/events
GET    /api/timetable
GET    /api/admin/overview
GET    /api/admin/users
POST   /api/ai/assistant
POST   /api/uploads
```

## MongoDB Collections

- Users
- Attendance
- Subjects
- Departments
- Courses
- Timetable
- Assignments
- Notes
- Notices
- Events
- Notifications
- Results
- Fees
- Library
- Hostel
- Transport
- Placements

## Deployment Guide

### MongoDB Atlas

1. Create a MongoDB Atlas project.
2. Create a database user.
3. Allow Render IPs or use `0.0.0.0/0` for development.
4. Copy the connection URI into `MONGODB_URI`.

### Backend on Render

1. Create a new Web Service.
2. Root directory: `backend`.
3. Build command:

```bash
npm install && npm run build
```

4. Start command:

```bash
npm start
```

5. Add environment variables from `backend/.env.example`.
6. Set `CLIENT_URL` to your Vercel frontend URL.

### Frontend on Vercel

1. Import the repository.
2. Root directory: `frontend`.
3. Add:

```env
NEXT_PUBLIC_API_URL=https://your-render-api.onrender.com/api
```

4. Deploy.

## Production Notes

- Replace the placeholder Google route with real OAuth token verification.
- Connect `/api/ai/assistant` to OpenAI or another LLM provider for production AI.
- Add Socket.IO or a managed realtime service for live notifications.
- Store refresh tokens in secure HTTP-only cookies for a stricter auth model.
- Add automated tests before a real launch.
