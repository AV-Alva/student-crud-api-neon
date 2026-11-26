# Student CRUD API — FastAPI + NeonDB

A REST API that creates, reads, updates, and deletes student records in a Neon PostgreSQL database using FastAPI, SQLAlchemy, Psycopg 3, and Pydantic v2.

## Features
- CRUD operations with persistent NeonDB storage
- Pydantic validation for names, email, age, and course
- Unique email constraint
- HTTP 201, 200, 204, 404, 409, 422 status codes
- Interactive Swagger UI

## Requirements
- Python 3.11+ (Python 3.13 is supported by current dependencies)
- A Neon PostgreSQL project and connection string

## Setup (Windows PowerShell)
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```
Replace the example `DATABASE_URL` in `.env` with your actual URL copied from the Neon Console > Connect page. Preserve `sslmode=require`. **Never commit `.env`.**

Run:
```powershell
python -m uvicorn main:app --reload
```
Swagger UI: http://127.0.0.1:8000/docs

The `students` table is automatically created at startup if it does not exist.

## Endpoints
| Method | Path | Success | Notes |
|---|---|---|---|
| POST | `/students` | 201 | Creates a student |
| GET | `/students` | 200 | Lists all students |
| GET | `/students/{student_id}` | 200 | Returns one student; 404 if missing |
| PUT | `/students/{student_id}` | 200 | Replaces all editable student fields; 404 if missing |
| DELETE | `/students/{student_id}` | 204 | Deletes a student; 404 if missing |

Invalid input returns 422; a duplicate email returns 409.

## Sample create payload
```json
{
  "name": "Asha Rao",
  "email": "asha.rao@example.com",
  "age": 21,
  "course": "Python"
}
```

The database assigns `id` automatically. `PUT` requires all four editable fields (`name`, `email`, `age`, `course`).

## Demo steps
1. POST a valid student and observe 201 and generated ID.
2. GET all students and observe the new row.
3. GET by that ID.
4. PUT with a new course and observe the updated record.
5. POST a duplicate email and observe 409.
6. POST with an invalid email or age and observe 422.
7. DELETE the student and observe 204 (empty body).
8. GET the deleted ID and observe 404.

## Verify data in Neon
In your Neon SQL Editor, run:
```sql
SELECT id, name, email, age, course FROM students ORDER BY id;
```

## GitHub
```powershell
git init
git add .
git commit -m "Build student CRUD API with FastAPI and NeonDB"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/student-crud-api-neon.git
git push -u origin main
```
Create the empty repository in GitHub first. Use the real remote URL. Never push `.env` or passwords.

## Notes
`Base.metadata.create_all()` is useful for a tutorial, but schema changes in a deployed app should use Alembic migrations. Database credentials must remain private.
