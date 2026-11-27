
# MADAR CRM

**Customer Relationship Management System**  
**Full-Stack Web Application | React · TypeScript · Node.js · Express.js · PostgreSQL**

MADAR CRM is a customer relationship management application designed to help organize customer records, monitor deals, coordinate employees, and manage daily tasks in one place.

The project brings together a React/TypeScript frontend, a Node.js/Express backend, and PostgreSQL-backed workflows. It was developed as a hands-on full-stack software project.

## Features

- **Customer Management:** Organize customer records and search or filter them.
- **Deal Tracking:** Manage sales opportunities and their associated information.
- **Task Management:** Create and manage tasks for daily operations.
- **Employee Management:** Maintain employee records and related workflows.
- **Business Settings:** Manage company-related settings.
- **Data Backup:** Export and import application data using JSON backup files in the settings interface.
- **Responsive Interface:** Access application screens through a structured web dashboard.
- **API Integration:** Connect frontend workflows to backend endpoints and PostgreSQL data.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, TypeScript, HTML, CSS |
| Backend | Node.js, Express.js, REST APIs |
| Database | PostgreSQL |
| Development Tools | Git, GitHub, npm |

## System Architecture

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

Some frontend settings and backup workflows also use browser-local storage. The API and database layers support server-backed workflows.

## Installation & Local Setup

### Requirements

- Node.js and npm
- PostgreSQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/alshawq/madar-crm.git
cd madar-crm
```

### 2. Install Dependencies

Install frontend dependencies:

```bash
npm install
```

Install backend dependencies:

```bash
cd server
npm install
```

### 3. Configure PostgreSQL

Create a PostgreSQL database named `madar_crm` and initialize the required tables.

Configure the backend environment variables:

```dotenv
PORT=3001
DB_HOST=localhost
DB_PORT=5432
DB_NAME=madar_crm
DB_USER=postgres
DB_PASSWORD=YOUR_LOCAL_DATABASE_PASSWORD
```

> Never commit real passwords or `.env` files to GitHub.

### 4. Start the Backend

From the `server` directory:

```bash
npx tsx watch src/index.ts
```

The backend uses port `3001` in the local configuration.

### 5. Start the Frontend

Open a second terminal and return to the project root:

```bash
cd ..
```

Check available scripts:

```bash
npm run
```

Use the development script defined in the project's `package.json`.

To build the frontend:

```bash
npm run build
```

## Screenshots

Application screenshots can be added for:

- Dashboard
- Customer Management
- Deals Management
- Tasks Management
- Employee Management

## Project Status

**Completed**

The project source code is available in this repository. Running it on a new machine requires local dependency, database, and environment configuration.

## Developer

**Omar Allozi**  
Full-Stack Developer  
Amman, Jordan

**GitHub:**  
https://github.com/alshawq

**LinkedIn:**  
https://www.linkedin.com/in/omar-allozi-612b69451

---

**Built by Omar Allozi**
