# School Database Management System

A database-connected school management web application built for our **Database Systems** course project. The app presents school records through a dashboard and management modules, reading and writing live data in a MySQL database named `school_db`.

> **Group project.** This was built by a team of four as a subject project. The schema, backend, frontend and testing were divided between us. See [Credits](#credits).

![Dashboard](assets/01-dashboard.png)

---

## Features

- **Dashboard** with live counts of students, teachers, classes and fee records, plus quick links into each module.
- **Students module** listing records retrieved from `school_db`: student ID, name, gender, date of birth, guardian details and class ID.
- **Search** across student records.
- **Add, Edit and Delete** actions on each student row, writing back to the database.
- **Navigation** for the other modules: Teachers, Classes, Subjects, Attendance and Fees.

| Students records | Students module |
| --- | --- |
| ![Students records](assets/02-students-records.png) | ![Students module](assets/03-students-module.png) |

---

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React (Vite) |
| Backend | Node.js |
| Database | MySQL (`school_db`) |
| Dev server | `http://localhost:5173` |

---

## How it runs

1. **Database.** Create the database and its tables in MySQL:

   ```sql
   CREATE DATABASE school_db;
   ```

2. **Backend.** Configure the connection details for MySQL, then start the API:

   ```bash
   cd server
   npm install
   npm start
   ```

3. **Frontend.** Start the React dev server:

   ```bash
   cd client
   npm install
   npm run dev
   ```

4. **Use it.** Open `http://localhost:5173`, land on the Dashboard, then use the sidebar to open Students, Teachers, Classes, Subjects, Attendance and Fees.

> Adjust the folder names above to match your local layout. Database credentials belong in a `.env` file and must never be committed; see `.gitignore`.

---

## Database tables

The app is built around the school's core records. Names below follow the modules in the app; edit them to match your own schema.

| Table | Holds |
| --- | --- |
| `students` | student ID, name, gender, date of birth, guardian details, class ID |
| `teachers` | teacher records |
| `classes` | class list referenced by students |
| `subjects` | subject list |
| `attendance` | attendance records |
| `fees` | fee records |

---

## What the project demonstrates

- A React interface reading and writing through a Node.js API into MySQL, not a hard-coded front end.
- A relational schema where a student row points at a class, so the dashboard counts come from the same tables the module pages render.
- Full CRUD on student records: create, search, edit and delete all persist to the database.
- A summary view whose numbers stay honest because they are queried, not stored twice.

---

## Limitations

Stated plainly, because a course project should be judged on what it actually does.

- **This repository is documentation only at present.** It holds the README and a
  `.gitignore`; the application code lives outside it.
- **No authentication or roles.** Anyone who can reach the dev server can read and
  modify every record. It is a single-user local tool, not a multi-user system.
- **Student records are the only full CRUD path.** Create, search, edit and delete
  are implemented for students. Teachers, Classes, Subjects, Attendance and Fees
  are navigation and summary views, so treat them as scaffolding rather than
  finished modules.
- **No validation before a write.** The add and edit forms send what is typed
  straight to the API, so an empty name or an impossible date reaches the database.
- **No pagination.** The students list loads every row in one request. That is fine
  for a class of forty and not fine for a school of four thousand.
- **Local development only.** Everything assumes `localhost` and the Vite dev
  server. There is no production build, no HTTPS, no reverse proxy and no
  deployment configuration.
- **One database account.** The app connects with whatever MySQL credentials sit in
  `.env`. There is no separate read-only account, no key rotation and no audit
  trail of who changed which record.
- **No test suite.** Correctness was checked by using the app, not by automated
  tests.
- **Screenshots are missing.** The three images referenced under `assets/` are not
  in the repository, so they render as broken images on this page.
- **No license.** Rights are not granted by default, which matters if anyone wants
  to reuse the code.

What this does not mean is that the project is broken. Within its scope, a single
operator on one machine managing a class list, it does the job. The gaps above are
the distance between a course submission and something a school could actually
run.

---

## Roadmap

- Authentication and roles, so staff and admin see different modules.
- Pagination and server-side search for large student lists.
- Validation on the add and edit forms before the write reaches the database.
- Reports and exports for fees and attendance.

---

## Credits

Course project for a Database Systems subject, built by a group of four. Members and roll numbers are listed in the submitted project report rather than here.

If you are one of the team and want your name on this repo, open a pull request or add yourself below:

- <!-- add team member -->
