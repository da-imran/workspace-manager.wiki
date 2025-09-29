# 🗂️ Workspace Manager

Welcome to the **Workspace Manager Wiki**. This is a Laravel-based task management app designed as a technical assessment. Here you’ll find documentation on setup, usage, features, and contribution guidelines.

---

## 📖 Table of Contents

* Introduction
* Features
* Tech Stack
* Getting Started
* Usage Guide
* Assessment Checklist
* License

---

## 📘 Page Details

### 1. Introduction
**Workspace Manager** is a simple Laravel-based task management system. It allows users to create personal workspaces, manage tasks with deadlines, and keep track of time in a human-readable way.

This project was built as a **technical assessment**, but I try to follow the real-world standards for Laravel applications.

---

### 📌 2. Features
- 🧑 User registration and login using **username, email, and password**
- 🗃️ Create and manage **workspaces**
- ✅ Add **tasks** to workspaces with a **required deadline (date & time)**
- 🔁 **Mark tasks** as completed or incomplete
- ⏳ **Human-readable time**:
  - Incomplete tasks: `⏳ 6 hours from now`.
  - Completed tasks: `✅ Completed 5 hours ago`.
  - Overdue tasks: `⚠️ Overdue (due on 3 hours ago)`.
- 🔒 Full **access control**:
  - Users can only view, edit, or delete **their own** workspaces and tasks
---

### 🧰 3. Tech Stack

- **Backend**: Laravel 12.21.0
- **Database**: PostgreSQL
- **Frontend**: Blade templates + Tailwind CSS
- **Authentication**: Laravel Breeze
- **Timezone**: All timestamps use `Asia/Kuala_Lumpur`

---

### 🚀 4. Getting Started 

### Prerequisites
- PHP 8.3+
- Composer
- PostgreSQL
- Node.js & npm

### Installation

1. Clone the repo
   ```
   git clone https://github.com/yourusername/workspace-manager.git
   cd workspace-manager
   ```

2. Install dependencies

   ```
   composer install
   npm install && npm run build
   ```

3. Configure environment

   ```
   cp .env.example .env
   php artisan key:generate
   ```

4. Setup PostgreSQL

   * Create database: `workspace_db`
   * Set DB username/password in `.env`

5. Run migrations

   ```bash
   php artisan migrate
   ```

6. Start server

   ```bash
   php artisan serve
   ```
   App runs at: [http://127.0.0.1:8000/](http://127.0.0.1:8000)

---

### 5. Usage Guide
1. Register with username, email, and password
2. Create a workspace
3. Add tasks under the workspace
4. Assign deadlines
5. Mark tasks completed/incomplete
6. View:
   - Remaining time (incomplete)
   - Time since completion (done)
   - Overdue notices
7. Only your tasks and workspaces are visible to you

---

### 6. Assessment Checklist
✅ Register/login with username, email, password  
✅ Create workspace  
✅ Add task with deadline  
✅ Mark task complete/incomplete  
✅ Human-readable time status  
✅ Authorization: users can only access their own data

---

### 7. License
This project is licensed under the [MIT License](https://opensource.org/licenses/MIT). <br>
The Laravel framework is open-source software maintained by [Laravel contributors](https://github.com/laravel/framework).

---