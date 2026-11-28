# GradeFlow – Coursework & Assignment Management Portal

A full-stack web application designed for students and study groups to manage coursework deadlines, collaborate with role-based permissions, attach/download assignment PDFs, and oversee platform activity through an administrative console.

## Live Deployment
- **Frontend & API (Vercel):** https://gradeflow-tau.vercel.app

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

## Seeded Test Accounts (Demo Only)
> **Note:** All accounts below use demo credentials seeded for evaluation.

### Admin Accounts
| Email | Password | Role |
| :--- | :--- | :--- |
| `student01@example.com` | `123456` | `admin` |
| `student02@example.com` | `123456` | `admin` |

### Standard User Accounts
| Email | Password | Role |
| :--- | :--- | :--- |
| `student03@example.com` | `123456` | `user` |
| `student04@example.com` | `123456` | `user` |
| `student05@example.com` | `123456` | `user` |

*(Verify the exact seeded emails and passwords in `backend/main.py` around line 66 before pushing.)*

## Local Setup Instructions

### 1. Backend (FastAPI)
```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate | macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn backend.main:app --reload