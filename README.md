<p align="center">
  <em>“🎓 Education is the most powerful weapon which you can use to change the world.”</em><br/>
  — Nelson Mandela ❤️
</p>

# 🎓 Education Services Management (ESM)

<p align="center">
  <b>An educational management system built with <br/>ASP.NET Core Web API + React (Vite)</b><br/>
  📚 Manage students, teachers, departments, courses, subjects, and attendance — all in one place!
</p>

---

## 🚀 Features

- 🔐 JWT Authentication (Login / Register)
- 🏫 Department, Course, Teacher Management
- 📚 Subject Allocation & Display
- 🧑‍🎓 Student CRUD with Profile Picture
- 📝 Attendance Tracking (with Date & Course)
- 📊 Role-Based Access (Admin, Teacher, Student)
- ⚙️ REST API with Entity Framework Core
- 💻 Responsive Frontend (React + Bootstrap)

---

## 🛠️ Technologies Used

| Frontend   | Backend       | Database   | Authentication |
|------------|---------------|------------|----------------|
| React.js   | ASP.NET Core  | SQL Server | JWT, Identity  |
| Vite       | EF Core       |            |                |

---

## ⚙️ Installation & Setup

### 🔧 Backend Setup (.NET 7/8)

```bash
git clone https://github.com/mdshohagkhan/Education-ServicesApiwithReact.git
cd Education-ServicesApiwithReact/backend

----

✅ Set your database connection string in appsettings.json:
"ConnectionStrings": {
  "DefaultConnection": "Server=.;Database=EduManageDb;Trusted_Connection=True;TrustServerCertificate=True;"
}

---

🔄 Apply migrations:
dotnet ef database update

---

▶️ Run the backend API:
dotnet run

---

💻 Frontend Setup (React + Vite)
cd ../frontend
npm install

----

🛠️ Create a .env file and set your API base URL:
VITE_API_URL=http://localhost:5000/api

----

▶️ Start frontend:
npm run dev

---

🌐 Open in browser: http://localhost:3000

----

🧪 Demo Credentials

```
🔑 Admin Login Info

📧 Email: admin@edu.com

🔐 Password: Admin123!

🧑‍💼 Role: Admin

💡 You can use this account to explore full features of the system.
````
---

.🎯 Usage Guide

.👉 Register or login as:

.👩‍💼 Admin — Full Access

.👨‍🏫 Teacher — Attendance + View

.👨‍🎓 Student — Own Attendance View

---

.🔍 Navigate between:

.🏢 Departments

.👩‍🏫 Teachers

.📘 Courses

.📚 Subjects

.🧑‍🎓 Students

.📝 Attendance

---

📸 Screenshots
Dashboard	Student Management	Attendance Module
| Dashboard                                      | Student Management                           | Attendance Module                                |
| ![Dashboard](public/screenshots/dashboard.png) | ![Students](public/screenshots/students.png) | ![Attendance](public/screenshots/attendance.png) |

---

🎥 Live Demo
📌 Replace YOUR_VIDEO_ID with your actual YouTube video ID.

----

🙌 Contribution & License

Feel free to ⭐ star this repo, fork it, and contribute!

Licensed under the MIT License.

<p align="center"> 📫 <strong>Contact</strong> <br/> 👨‍💻 Developed with ❤️ by <b>Md Shohag Miah</b> <br/> 📧 <a href="mailto:devshohag3@gmail.com">devshohag3@gmail.com</a> <br/> 🌐 <a href="https://github.com/mdshohagkhan" target="_blank">GitHub Profile</a> </p> ```
