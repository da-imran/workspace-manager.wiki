# 🗂️ Workspace Manager – Wiki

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

## About Laravel
<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>
<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

- [Simple, fast routing engine](https://laravel.com/docs/routing).
- [Powerful dependency injection container](https://laravel.com/docs/container).
- Multiple back-ends for [session](https://laravel.com/docs/session) and [cache](https://laravel.com/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/docs/eloquent).
- Database agnostic [schema migrations](https://laravel.com/docs/migrations).
- [Robust background job processing](https://laravel.com/docs/queues).
- [Real-time event broadcasting](https://laravel.com/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

---

### 2. Features
- 🧑 **User Authentication**: Register/login with username, email, and password.
- 🗃️ **Workspaces**: Create and manage multiple workspaces.
- ✅ **Tasks**: Add tasks under workspaces with deadlines.
- 🔁 **Completion Status**: Mark tasks as completed or incomplete.
- ⏳ **Human-readable time**:
  - Incomplete: ⏳ 6 hours from now
  - Completed: ✅ Completed 5 hours ago
  - Overdue: ⚠️ Overdue (due 3 hours ago)
- 🔒 **Access Control**: Each user can only access their own data.

---

### 3. Tech Stack
# Tech Stack

- **Backend**: Laravel 12.21.0
- **Database**: PostgreSQL
- **Frontend**: Blade templates + Tailwind CSS
- **Authentication**: Laravel Breeze
- **Timezone**: All timestamps use `Asia/Kuala_Lumpur`

---

### 4. Getting Started 

## Prerequisites
- PHP 8.3+
- Composer
- PostgreSQL
- Node.js & npm

## Installation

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