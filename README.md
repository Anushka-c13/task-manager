# Task Manager — Full Stack App

A full-stack task management application.
**Frontend:** HTML + CSS + Vanilla JS
**Backend:** Node.js + Express
**Database:** MongoDB (Mongoose)
**Auth:** JWT + bcryptjs

---

## Quick Start

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env        # edit MONGO_URI and JWT_SECRET
npm run dev                 # starts at http://localhost:5000
```

### 2. Frontend

Open with VS Code Live Server → right-click `frontend/index.html` → "Open with Live Server"

Or via terminal:
```bash
cd frontend
npx serve . -p 5500
# Visit http://localhost:5500
```

> Make sure `CLIENT_ORIGIN` in `.env` matches your frontend URL.

---

## API Endpoints

### Auth — `/api/auth`
| Method | Route | Description |
|--------|-------|-------------|
| POST | `/register` | Create account → returns JWT |
| POST | `/login` | Login → returns JWT |
| GET | `/me` | Get current user (protected) |

### Tasks — `/api/tasks` *(all protected)*
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/` | Get all tasks (filter: `?status=&priority=&sort=`) |
| GET | `/:id` | Get single task |
| POST | `/` | Create task |
| PUT | `/:id` | Update task |
| DELETE | `/:id` | Delete task |
| PATCH | `/:id/toggle` | Toggle complete/incomplete |

---

## Project Structure

```
task-manager/
├── backend/
│   ├── server.js                  ← Express entry point
│   ├── .env.example               ← Environment config template
│   ├── package.json
│   ├── config/
│   │   └── db.js                  ← MongoDB connection
│   ├── models/
│   │   ├── User.js                ← User schema (bcrypt)
│   │   └── Task.js                ← Task schema
│   ├── controllers/
│   │   ├── authController.js      ← Register / Login / Me
│   │   └── taskController.js      ← Full CRUD + toggle
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── taskRoutes.js
│   └── middleware/
│       └── authMiddleware.js      ← JWT verification
│
└── frontend/
    ├── index.html                 ← Login page
    ├── register.html              ← Signup page
    ├── dashboard.html             ← Main task UI
    ├── css/
    │   └── style.css              ← All styles
    └── js/
        ├── auth.js                ← Login / register / logout / token
        └── tasks.js               ← CRUD + render + filters + modal
```

---

## Features

- User registration and login with hashed passwords (bcrypt)
- JWT-protected API routes
- Create, read, update, delete tasks
- Toggle task complete / incomplete
- Priority levels: Low / Medium / High
- Status tracking: Pending / In Progress / Completed
- Due dates with overdue highlighting
- Filter by status and priority
- Sort by date or priority
- Live stats dashboard
- Keyboard shortcuts: `N` = new task, `Esc` = close modal

---

## Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `PORT` | Server port | `5000` |
| `MONGO_URI` | MongoDB connection string | `mongodb://localhost:27017/taskmanager` |
| `JWT_SECRET` | Secret key for signing JWTs | any long random string |
| `JWT_EXPIRES_IN` | Token expiry | `7d` |
| `CLIENT_ORIGIN` | Frontend URL for CORS | `http://127.0.0.1:5500` |

---

## Deployment Notes

- **Backend:** Deploy to Railway, Render, or any Node.js host
- **Database:** Use MongoDB Atlas for a free cloud DB
- **Frontend:** Deploy to Netlify, Vercel, or GitHub Pages
- Update `API_BASE` in `frontend/js/auth.js` and `tasks.js` to your live backend URL
- Update `CLIENT_ORIGIN` in `.env` to your live frontend URL
