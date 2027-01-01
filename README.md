# UCEOU Student Portal

A full-stack student and administration portal for University College of Engineering, Osmania University. The application provides student, parent, and administrator dashboards, academic records, enrollment, career tools, and live job and internship listings.

## Features

### Student portal
- Student login and enrollment
- Profile, attendance, internal marks, results, fees, and timetable views
- CGPA calculator
- Resume and skills builder
- Branch-based job and internship recommendations
- Light and dark themes
- Session timeout warning

### Parent portal
- Student lookup using the student roll number and password
- Attendance and academic performance overview

### Admin portal
- Administrator dashboard and department statistics
- Student search and filtering
- Add, view, and manage student records
- Update marks, attendance, fee status, and fee amounts
- Generate attendance and academic reports

### Career portal
- Searches jobs and internships through the JSearch API on RapidAPI
- Filters opportunities by department and student skills
- Shows salary, location, posting date, application deadline, and match score
- Caches API results for one hour

## Tech stack

- **Frontend:** HTML, CSS, vanilla JavaScript
- **Backend:** Node.js, Express
- **Data:** In-memory JavaScript student records
- **Career API:** JSearch via RapidAPI
- **Supporting packages:** Axios, CORS, body-parser, dotenv, node-cache

## Project structure

```text
.
├── index.html   # Application pages and layouts
├── style.css    # Portal themes and component styles
├── script.js    # Student, parent, and career portal behavior
├── admin.js     # Administrator dashboard behavior
├── server.js    # Express server and API routes
├── database.js  # Demo student and administrator records
└── package.json # Dependencies and npm scripts
```

## Getting started

### Prerequisites

- Node.js 18 or newer
- npm
- A JSearch API key from RapidAPI (optional; required for live listings)

### Installation

```bash
git clone https://github.com/sanjanaapp/uceou-website-clone.git
cd uceou-website-clone
npm install
```

### Environment setup

Create a `.env` file in the project root:

```dotenv
PORT=3001
JSEARCH_API_KEY=your_rapidapi_key_here
JSEARCH_API_HOST=jsearch.p.rapidapi.com
```

`JSEARCH_API_KEY` and `JSEARCH_API_HOST` are only needed for live job and internship searches. The rest of the portal works without them.

### Run locally

```bash
npm start
```

Open <http://localhost:3001>.

For automatic restarts during development:

```bash
npm run dev
```

## Demo accounts

| Role | Login |
|---|---|
| Student | Roll: `21UCECS001` / Password: `student123` |
| Student | Roll: `20UCECS001` / Password: `nisha123` |
| Parent | Use a student's roll number and password |
| Admin | Username: `admin` / Password: `admin@uceou123` |

Demo credentials are provided for local development and demonstration only.

## API overview

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/student/login` | Authenticate a student or parent |
| `POST` | `/api/admin/login` | Authenticate an administrator |
| `POST` | `/api/enroll` | Enroll a new student |
| `GET` | `/api/student/:roll` | Get student details |
| `PUT` | `/api/student/skills/:roll` | Save student skills |
| `GET` | `/api/admin/students` | List all students |
| `GET` | `/api/admin/stats` | Get dashboard statistics |
| `POST` | `/api/admin/students` | Add a student |
| `PUT` | `/api/admin/marks/:roll` | Update student marks |
| `PUT` | `/api/admin/attendance/:roll` | Update student attendance |
| `PUT` | `/api/admin/fee/:roll` | Update fee details |
| `GET` | `/api/jobs` | Search full-time roles |
| `GET` | `/api/internships` | Search internships |
| `GET` | `/api/search-jobs` | Search with a custom query |
| `GET` | `/api/health` | Check server and API status |

## Data persistence

This is a demonstration application. Student, enrollment, marks, attendance, fees, and skills are stored in memory through `database.js` and `server.js`. Changes are reset when the server restarts.

Before using this project in production, replace the in-memory store with a database and add secure password hashing, server-side authorization, input validation, session or token authentication, and environment-specific secrets management.