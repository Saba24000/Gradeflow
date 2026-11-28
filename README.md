# GradeFlow – Coursework & Assignment Management Portal

A full-stack web application designed for students and study groups to manage coursework deadlines, collaborate with role-based permissions, attach/download assignment PDFs, and oversee platform activity through an administrative console.

## Live Deployment
- **Frontend & API (Vercel):** https://gradeflow-tau.vercel.app
- **API Documentation (Swagger):** https://gradeflow-tau.vercel.app/docs

## Tech Stack
- **Frontend:** React, TypeScript, Vite
- **Backend:** FastAPI (Python), SQLAlchemy
- **Database:** PostgreSQL
- **Security:** JWT Authentication (`python-jose`, `bcrypt`) & Role-Based Access Control (RBAC)

## Key Features
- **Authentication & Profile Management:** User registration, JWT login, profile editing, password updates, and session handling.
- **Assignment CRUD & PDF Attachments:** Create, search, filter, edit, delete, and export assignments (`.DOC` / `.PDF`), plus attach and download PDF files (up to 3 MB) persisted in PostgreSQL.
- **Shared Study Groups & Scoped RBAC:** Create study groups, invite members, and enforce granular permissions (`owner`, `editor`, `viewer`) with `403 Forbidden` protection on unauthorized actions.
- **Admin Dashboard:** Platform-wide statistics, user management (role updates, ban/unban), content moderation, and audit logging.

## Test Accounts & Shared Study Group
> **Note:** Account passwords are provided only in the submission form and PDF report, not in this README.

### User IDs & Roles
| User ID / Email | Role |
| :--- | :--- |
| `student01@example.com` | `admin` |
| `student02@example.com` | `admin` |
| `user01@example.com` | `user` |
| `user02@example.com` | `user` |
| `user03@example.com` | `user` |

### Shared Study Group (Mixed Permissions)
- **Group Name:** `CSE309 Study Group`
- **Owner (`student01@example.com`):** Full control (manage members, rename/delete group, edit all tasks)
- **Editor (`user01@example.com`):** Create and update group tasks
- **Viewer (`user02@example.com`):** Read-only access to group tasks

## Local Setup Instructions

### 1. Backend (FastAPI)
```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate | macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn backend.main:app --reload