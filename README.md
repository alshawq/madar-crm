
# MADAR CRM

### Customer Relationship Management System

**Full-Stack Web Application | React · TypeScript · Node.js · Express.js · PostgreSQL**

MADAR CRM is a customer relationship management application designed to help businesses organize customer information, manage sales opportunities, coordinate employees, track tasks, and monitor business performance through a centralized dashboard.

The project features an Arabic right-to-left (RTL) interface and a full-stack architecture connecting React and TypeScript with Node.js, Express.js, and PostgreSQL.

**Developed by Omar Allozi.**

---

## 🚀 Key Features

### 📊 Business Dashboard
- Overview of business activities
- Customer and deal statistics
- Active sales opportunities
- Pending tasks and recent activities

### 👥 Customer Management
- Add, edit, and delete customers
- Organize customer information
- Search customer records
- Track customer status
- PostgreSQL database integration

### 💼 Deals & Sales Management
- Create and manage sales opportunities
- Track deal values and sales stages
- Search and filter deals
- Monitor active and completed deals
- Manage commercial opportunities

### ✅ Task Management
- Create, edit, and delete tasks
- Assign tasks to employees
- Set task priorities and deadlines
- Track task completion status
- Manage daily business activities

### 🧑‍💼 Employee Management
- Manage employee information
- Organize departments and job roles
- Track employee status
- Assign and monitor responsibilities

### 📈 Reports & Analytics
- Customer statistics
- Sales performance reports
- Deal stage analysis
- Task status and priority reports
- Employee performance overview
- Printable reports

### ⚙️ System Settings
- Business configuration
- Application preferences
- JSON data backup and restoration

### 🌐 Arabic RTL Support
- Arabic user interface
- Right-to-left dashboard layout
- Responsive interface components
- Organized navigation system

---

## 🛠️ Technology Stack

| Layer | Technologies |
|-------|--------------|
| Frontend | React, TypeScript, HTML5, CSS3 |
| Backend | Node.js, Express.js |
| Database | PostgreSQL |
| API | REST APIs |
| Version Control | Git, GitHub |
| Package Manager | npm |

---

## 🏗️ System Architecture

MADAR CRM follows a full-stack architecture:

```text
        React + TypeScript
                |
                v
           REST APIs
                |
                v
       Node.js + Express.js
                |
                v
           PostgreSQL
```

The frontend handles the user interface and interactions, while the backend processes API requests and communicates with the database.

Some settings and backup workflows also use browser-local storage.

---

## 📸 Application Screenshots

The following screenshots showcase the MADAR CRM Arabic RTL interface using demonstration data.

### 🏠 Main Dashboard

Business overview with customer statistics, active deals, sales information, and recent tasks.

![MADAR CRM Dashboard](screenshots/dashboard.png)

<details>
<summary><strong>📷 Click to view more screenshots</strong></summary>

### 👥 Customer Management

Customer records with search functionality, customer details, and management actions.

![Customer Management](screenshots/customers.png)

### 💼 Deals & Sales Management

Sales opportunities, deal stages, values, and business transactions.

![Deals and Sales](screenshots/deals.png)

### ✅ Task Management

Task assignments, priorities, deadlines, and progress tracking.

![Task Management](screenshots/tasks.png)

### 🧑‍💼 Employee Management

Employee records, departments, job roles, and assigned tasks.

![Employee Management](screenshots/employees.png)

### 📊 Sales Performance Reports

Business statistics, sales analysis, and deal performance.

![Sales Reports](screenshots/reports-overview.png)

### 📈 Team Performance Reports

Task status, employee workload, and team performance information.

![Team Performance](screenshots/reports-team.png)

</details>

---

## 💻 Installation & Local Setup

### Prerequisites

Before running the project, install:

- Node.js
- npm
- PostgreSQL
- Git
- Visual Studio Code or another code editor

### 1. Clone the Repository

```bash
git clone https://github.com/alshawq/madar-crm.git
cd madar-crm
```

### 2. Install Frontend Dependencies

```bash
npm install
```

### 3. Install Backend Dependencies

```bash
cd server
npm install
```

### 4. Configure PostgreSQL

Create a local PostgreSQL database and initialize the required application tables.

Example development configuration:

```dotenv
PORT=3001
DB_HOST=localhost
DB_PORT=5432
DB_NAME=madar_crm
DB_USER=postgres
DB_PASSWORD=YOUR_LOCAL_DATABASE_PASSWORD
```

Adjust the configuration to match the database setup and environment variables required by your local project.

**Security Note:** Never upload real passwords, database credentials, or private `.env` files to GitHub.

### 5. Start the Backend

From the `server` directory, the development command used for this project was:

```bash
npx tsx watch src/index.ts
```

The backend uses port `3001` in the local development configuration.

### 6. Start the Frontend

Open a new terminal and navigate to the project root:

```bash
cd madar-crm
```

Install dependencies if they are not already installed:

```bash
npm install
```

Check the available scripts:

```bash
npm run
```

Run the development script defined in the root `package.json`.

To build the frontend:

```bash
npm run build
```

---

## 🎯 Project Objectives

- Simplify customer relationship management
- Organize sales opportunities and workflows
- Improve employee and task coordination
- Support data-driven business decisions
- Provide structured business reporting
- Build an Arabic-friendly management platform
- Demonstrate full-stack development skills

---

## ✅ Project Status

**Completed — Full-Stack CRM Application**

MADAR CRM was developed as a practical business management system demonstrating frontend development, backend integration, database management, and administrative workflows.

The repository contains the project source code. Running the application locally requires dependency installation and database configuration.

---

## 👨‍💻 Developer

### Omar Allozi

**Full-Stack Developer**

📍 Amman, Jordan

Specialized in developing web applications, management dashboards, REST APIs, and database-driven business systems.

### Connect With Me

**GitHub:**  
https://github.com/alshawq

**LinkedIn:**  
https://www.linkedin.com/in/omar-allozi-612b69451

---

⭐ If you find this project interesting, feel free to explore the repository.

**Designed & Developed by Omar Allozi**
