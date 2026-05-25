# Student Information Management System

A full-stack web application for managing student information, academic records, attendance, and announcements — built with the **MERN stack** (MongoDB, Express.js, React, Node.js).

## Features

### Teacher Portal
- **Dashboard** — Overview of total students and subject teachers with notice board
- **Student Management** — Admit, view, update, and delete students
- **Subject Management** — Add, edit, and remove subjects with instructor details
- **Announcements** — Post and manage announcements for students
- **Attendance** — Update and track student attendance
- **Internal Assessment** — Manage IA1, IA2, IA3 marks for all subjects
- **Exam Results** — Manage external and internal exam marks

### Student Portal
- **Dashboard** — View personal info (Basic/Personal/Parent tabs) and notice board
- **Announcements** — View all posted announcements
- **Subject Details** — View enrolled subjects and instructor info
- **Internal Assessment** — View IA marks with color-coded averages
- **Exam Results** — View final exam results with pass/fail status
- **Attendance** — View attendance with interactive doughnut chart

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 19 (Vite), React Router, Axios, Chart.js |
| Backend | Node.js, Express.js |
| Database | MongoDB (Mongoose ODM) |
| Auth | JWT (JSON Web Tokens), bcryptjs |

## Getting Started

### Prerequisites
- **Node.js** (v18+)
- **MongoDB** (running locally on port 27017, or MongoDB Atlas)

### Installation

```bash
# Install backend dependencies
cd server
npm install

# Install frontend dependencies
cd ../client
npm install
```

### Seed Sample Data (Optional)

```bash
cd server
npm run seed
```

This loads 5 students, 6 subjects, 1 teacher, attendance records, internal marks, and exam marks.

### Run the Application

```bash
# Terminal 1 — Start backend (port 5000)
cd server
npm start

# Terminal 2 — Start frontend (port 5173)
cd client
npm run dev
```

Open **http://localhost:5173** in your browser.

### Default Credentials (after seeding)

| Role | Username/ID | Password |
|------|------------|----------|
| Teacher | `Thirumalai` | `password123` |
| Student | `ST001` | `student123` |

## Project Structure

```
├── server/
│   ├── config/db.js           # MongoDB connection
│   ├── middleware/auth.js     # JWT authentication
│   ├── models/                # 7 Mongoose schemas
│   ├── routes/                # 7 REST API routes
│   ├── seed/seed.js           # Sample data seeder
│   ├── server.js              # Express entry point
│   └── package.json
├── client/
│   ├── src/
│   │   ├── components/        # Navbar, Sidebar, Layout
│   │   ├── context/           # AuthContext (JWT state)
│   │   ├── pages/             # 17 page components
│   │   ├── api.js             # Axios instance
│   │   ├── App.jsx            # Routes
│   │   └── App.css            # Dark theme styles
│   ├── index.html
│   └── package.json
├── .gitignore
└── README.md
```

## API Endpoints

| Method | Endpoint | Description |
|--------|---------|-------------|
| POST | `/api/auth/student/register` | Student signup |
| POST | `/api/auth/student/login` | Student login |
| POST | `/api/auth/teacher/register` | Teacher signup |
| POST | `/api/auth/teacher/login` | Teacher login |
| GET | `/api/students` | List all students |
| GET | `/api/students/:id` | Get student by ID |
| POST | `/api/students` | Admit new student |
| PUT | `/api/students/:id` | Update student |
| DELETE | `/api/students/:id` | Delete student |
| GET/POST/DELETE | `/api/subjects` | Subject CRUD |
| GET/POST/DELETE | `/api/announcements` | Announcement CRUD |
| GET/PUT | `/api/attendance/:studentId` | Attendance |
| GET/PUT | `/api/internals/:studentId` | Internal marks |
| GET/PUT | `/api/exams/:studentId` | Exam marks |

## License

This project is open source and available under the [MIT License](LICENSE).
