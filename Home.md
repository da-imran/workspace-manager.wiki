# 🗂️ Workspace Manager – Wiki

Welcome to the **Workspace Manager Wiki**. This is a Laravel-based task management app designed as a technical assessment. Here you’ll find documentation on setup, usage, features, and contribution guidelines.

---

## 📖 Table of Contents

* [Introduction](./Introduction.md)
* [Features](./Features.md)
* [Tech Stack](./Tech-Stack.md)
* [Getting Started](./Getting-Started.md)
* [Usage Guide](./Usage-Guide.md)
* [Assessment Checklist](./Assessment-Checklist.md)
* [License](./License.md)

---

## 📘 Page Details

### 1. Introduction (`Introduction.md`)

```markdown
# Introduction

**Workspace Manager** is a simple Laravel-based task management system.  
It allows users to create personal workspaces, manage tasks with deadlines, and keep track of time in a human-readable way.

This project was built as a **technical assessment**, but follows real-world standards for Laravel applications.

---

## About Laravel
Laravel is a modern PHP framework that simplifies:
- Routing
- Dependency injection
- Session and cache backends
- Database ORM (Eloquent)
- Schema migrations
- Background job processing
- Real-time broadcasting

[Learn more about Laravel →](https://laravel.com/docs)
```

---

### 2. Features (`Features.md`)

```markdown
# Features

- 🧑 **User Authentication**: Register/login with username, email, and password.
- 🗃️ **Workspaces**: Create and manage multiple workspaces.
- ✅ **Tasks**: Add tasks under workspaces with deadlines.
- 🔁 **Completion Status**: Mark tasks as completed or incomplete.
- ⏳ **Human-readable time**:
  - Incomplete: ⏳ 6 hours from now
  - Completed: ✅ Completed 5 hours ago
  - Overdue: ⚠️ Overdue (due 3 hours ago)
- 🔒 **Access Control**: Each user can only access their own data.
```

---

### 3. Tech Stack (`Tech-Stack.md`)

```markdown
# Tech Stack

- **Backend**: Laravel 12.21.0
- **Database**: PostgreSQL
- **Frontend**: Blade templates + TailwindCSS
- **Authentication**: Laravel Breeze
- **Timezone**: All timestamps use `Asia/Kuala_Lumpur`

---
```

---

### 4. Getting Started (`Getting-Started.md`)

````markdown
# Getting Started

## Prerequisites
- PHP 8.3+
- Composer
- PostgreSQL
- Node.js & npm

## Installation

1. Clone the repo
   ```bash
   git clone https://github.com/yourusername/workspace-manager.git
   cd workspace-manager
````

2. Install dependencies

   ```bash
   composer install
   npm install && npm run build
   ```

3. Configure environment

   ```bash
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

````

---

### 5. Usage Guide (`Usage-Guide.md`)
```markdown
# Usage Guide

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
````

---

### 6. Assessment Checklist (`Assessment-Checklist.md`)

```markdown
# Assessment Requirements

✅ Register/login with username, email, password  
✅ Create workspace  
✅ Add task with deadline  
✅ Mark task complete/incomplete  
✅ Human-readable time status  
✅ Authorization: users can only access their own data
```

---

### 7. License (`License.md`)

```markdown
# License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).

The Laravel framework is open-source software maintained by [Laravel contributors](https://github.com/laravel/framework).
```

---

## ✅ Next Steps

* Copy these pages into your GitHub Wiki
* Link them via the sidebar (`_Sidebar.md`) for quick navigation
* Add screenshots or GIFs in **Usage Guide** to make it more user-friendly