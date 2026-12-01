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
