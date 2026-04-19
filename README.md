# TaskFlow — Full Stack Task Manager

A full-stack task management app built with **FastAPI + React**. Features user authentication with JWT, full CRUD for tasks, filtering by status/priority, and a clean dark UI.

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.11+, FastAPI |
| Database | SQLite + SQLAlchemy ORM |
| Auth | JWT (python-jose) + bcrypt (passlib) |
| Frontend | React 18 + Vite |
| Routing | React Router v6 |
| HTTP | Axios (with interceptors) |
| State | React Context API |

---

## 📁 Project Structure

```
taskflow/
├── backend/
│   ├── main.py              # FastAPI app + CORS + router registration
│   ├── database.py          # SQLAlchemy engine + session + get_db dependency
│   ├── models.py            # User & Task SQLAlchemy models
│   ├── schemas.py           # Pydantic request/response schemas
│   ├── auth.py              # JWT creation + password hashing + get_current_user
│   ├── requirements.txt
│   └── routers/
│       ├── auth.py          # POST /register, POST /login, GET /me
│       └── tasks.py         # GET / POST / PUT / DELETE / PATCH /toggle
│
└── frontend/
    ├── vite.config.js       # Proxy /api → localhost:8000
    ├── src/
    │   ├── api/client.js    # Axios instance + all API call functions
    │   ├── context/
    │   │   └── AuthContext.jsx   # Global user state + loginUser/logoutUser
    │   ├── components/
    │   │   ├── ProtectedRoute.jsx
    │   │   ├── TaskCard.jsx
    │   │   └── TaskModal.jsx
    │   └── pages/
    │       ├── AuthPage.jsx      # Login + Register (shared component)
    │       └── Dashboard.jsx     # Main task manager page
    └── package.json
```

---

## 🚀 Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/taskflow.git
cd taskflow
```

### 2. Run the Backend

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Start the server
uvicorn main:app --reload
```

Backend runs at: **http://localhost:8000**
API docs at: **http://localhost:8000/docs** ← interactive Swagger UI!

### 3. Run the Frontend

```bash
cd frontend

npm install
npm run dev
```

Frontend runs at: **http://localhost:5173**

> The Vite proxy forwards all `/api/*` requests to `localhost:8000` — no CORS issues.

---

## 📡 API Endpoints

### Auth
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register new user, returns JWT |
| POST | `/api/auth/login` | Login, returns JWT |
| GET | `/api/auth/me` | Get current user (protected) |

### Tasks (all protected)
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/tasks` | List tasks (filter: `?status=todo&priority=high`) |
| POST | `/api/tasks` | Create task |
| PUT | `/api/tasks/{id}` | Update task |
| PATCH | `/api/tasks/{id}/toggle` | Toggle complete/incomplete |
| DELETE | `/api/tasks/{id}` | Delete task |

---

## 🧠 Concepts Covered (Intermediate Level)

**Backend**
- FastAPI dependency injection (`Depends`)
- SQLAlchemy ORM with relationships & foreign keys
- Pydantic v2 schemas for validation
- JWT authentication flow (register → token → protected routes)
- bcrypt password hashing
- Query parameter filtering
- HTTP status codes and error handling

**Frontend**
- React Context API for global auth state
- Axios interceptors (auto-attach JWT, auto-logout on 401)
- React Router v6 protected routes
- Controlled forms with validation
- `useEffect` for data fetching on filter change
- Optimistic UI updates (toggle, delete without refetch)
- Component composition

---

## 🔮 Ideas to Extend

- [ ] Task categories / labels
- [ ] Drag-and-drop Kanban board
- [ ] Due date email reminders
- [ ] Team workspaces (shared tasks)
- [ ] Migrate from SQLite → PostgreSQL for production
- [ ] Deploy: Railway (backend) + Vercel (frontend)

---

## 📄 License

MIT
