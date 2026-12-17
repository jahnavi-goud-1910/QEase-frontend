# QEase: Simplifying College Service Queues

> A Full-Stack Digital Queue Management System for Universities & Colleges.

[![Java](https://img.shields.io/badge/Java-21%20LTS-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.4-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-18-blue.svg)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-8.3-purple.svg)](https://vitejs.dev/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-blue.svg)](https://www.mysql.com/)

---

## 1. Project Overview
**QEase** is an end-to-end digital queue management web application engineered for college offices and student support services. Instead of students having to physically stand in crowded queues outside administrative sections, examination cells, fee counters, or libraries, students can join queues virtually from anywhere on campus, monitor their queue position and estimated wait time, receive turn notifications, and show up right when their token is called.

College staff can manage their designated service counter, call students following strict FIFO order, serve them, and track metrics. Administrators have centralized visibility over all campus queues, counter assignments, and analytics.

---

## 2. Problem Statement & Objectives
### The Problem
- **Time Wastage**: Students spend hours waiting in physical lines outside administrative departments instead of attending classes or study sessions.
- **Congestion**: Administrative halls become chaotic during peak periods (fee deadlines, exam hall-ticket distributions, semester admissions).
- **Lack of Transparency**: Students have no visibility into how long a service will take or when their turn will come.
- **Inefficient Staff Resource Allocation**: Administrative heads cannot easily see which counters are overwhelmed or underutilized.

### Objectives
1. Eliminate physical queues across university service points.
2. Provide real-time queue position and accurate estimated wait time predictions.
3. Guarantee fair, FIFO token handling.
4. Provide dedicated, role-guarded portals for **Students**, **Staff**, and **Administrators**.
5. Supply comprehensive analytics (token volume, average wait time, service duration, and counter utilization) using real database records.

---

## 3. Technology Stack

### Frontend
- **Framework**: React 18 with Vite
- **Routing**: React Router DOM v6
- **HTTP Client**: Axios with JWT Bearer Token Request/Response Interceptor
- **Data Visualization**: Recharts (Responsive bar, pie, and line charts)
- **UI Components & Icons**: Lucide React & Canvas Confetti
- **Styling**: Vanilla CSS Design System with dark mode, glassmorphism, responsive grid, and CSS variables

### Backend
- **Language / Runtime**: Java 21 LTS
- **Framework**: Spring Boot 3.2.4
- **Security**: Spring Security 6 with stateless JWT Authentication & BCrypt Password Hashing
- **ORM / Persistence**: Spring Data JPA / Hibernate
- **Validation**: Jakarta Bean Validation
- **Database Support**: MySQL 8.0+ production database with fallback H2 in-memory engine

### Database
- **Engine**: MySQL 8 (Normalized schema, Foreign Keys, Indexes, Constraints)

---

## 4. Key Features by Role

### 🎓 Student Module
- **Registration & JWT Login**: Secure onboarding with email validation and encrypted passwords.
- **Service Browser**: View available college services with live queue lengths and estimated wait times.
- **Take Digital Token**: Instantly generates an incremental token (e.g. `EXAM-001`) with automatic FIFO queue placement.
- **Active Token Tracker**: Prominently displays:
  - Token Number & Service Name
  - Real-time Queue Position (e.g. `#2`)
  - People Ahead Countdown
  - Dynamic Estimated Waiting Time
  - Current Status Badge (`WAITING`, `CALLED`, `SERVING`, `COMPLETED`, `CANCELLED`)
- **Turn Approaching Alert**: In-app notifications when the student is within 2 people of being called.
- **Cancel Queue Token**: Cancel an active ticket with confirmation modal.
- **Queue History**: View complete historical record of completed and cancelled tokens.

### 👨‍💼 Staff Module
- **Counter & Service Portal**: Shows assigned counter name, number, and service.
- **Live Waiting Queue**: Real-time table of waiting students ordered strictly by issue timestamp (FIFO).
- **Call Next Student**: One-click action to call the earliest waiting student.
- **Start Serving**: Transitions token status to `SERVING` and starts service duration tracking.
- **Complete Token**: Finalizes ticket with optional resolution notes.
- **Skip Student**: Flags token as `SKIPPED` if student does not appear at counter.

### 🛡️ Admin Module
- **Dashboard Overview**: Metrics for Total Students, Total Staff, Active Services, Active Counters, Waiting Tokens, Serving, Completed, and Cancelled.
- **Service Management**: Create, edit, toggle active status, and configure estimated service duration.
- **Counter Management**: Create counters, assign college services, and assign staff members.
- **Staff & Student Management**: Add new staff, toggle user activation status.
- **Real Analytics (Powered by Recharts)**:
  - Daily Token Volume (Last 7 days)
  - Volume Breakdown by College Service
  - Peak Traffic Hours (8 AM - 5 PM)
  - Counter Utilization & Processing Output
  - Real Average Wait Times & Service Durations

---

## 5. Project Directory Structure
```
QEase/
├── database/
│   └── qease_database.sql           # MySQL 8 schema creation script & seed data
├── backend/                         # Spring Boot 3 Java 21 REST API
│   ├── src/
│   │   ├── main/java/com/qease/
│   │   │   ├── config/              # SecurityConfig, WebConfig
│   │   │   ├── controller/          # Auth, StudentQueue, Staff, Admin, Service controllers
│   │   │   ├── dto/                 # Request & Response DTOs
│   │   │   ├── entity/              # User, ServiceEntity, Counter, QueueToken, Notification
│   │   │   ├── exception/           # Custom exceptions & GlobalExceptionHandler
│   │   │   ├── repository/          # Spring Data JPA repositories
│   │   │   ├── security/            # JwtUtils, UserDetailsServiceImpl, AuthTokenFilter
│   │   │   ├── service/             # QueueService, StaffService, AdminService, AnalyticsService
│   │   │   └── QEaseApplication.java
│   │   └── resources/
│   │       └── application.properties
│   ├── src/test/java/com/qease/     # Automated JUnit 5 & Spring Boot Test suites
│   ├── pom.xml
│   └── mvnw.cmd
├── frontend/                        # React + Vite Single Page Application
│   ├── src/
│   │   ├── components/              # Navbar, TokenCard, ProtectedRoute
│   │   ├── context/                 # AuthContext
│   │   ├── pages/                   # Landing, Login, Register, Student, Staff, Admin
│   │   ├── services/                # Axios API client with JWT interceptor
│   │   ├── App.jsx                  # React Router routes
│   │   ├── index.css                # Glassmorphic Dark Design System
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── docs/                            # Documentation with Mermaid Diagrams
│   ├── architecture.md
│   ├── database.md
│   ├── api.md
│   └── testing.md
├── .env.example
├── .gitignore
└── README.md
```

---

## 6. Demo Accounts & Credentials

For evaluation and testing, you can click the **1-Click Demo Login** buttons on `/login` or enter the credentials below:

| Role | Email | Password |
|---|---|---|
| **Admin** | `admin@college.edu` | `password123` |
| **Staff - Examination (C-101)** | `staff.exam@college.edu` | `password123` |
| **Staff - Accounts Desk (C-102)** | `staff.fees@college.edu` | `password123` |
| **Staff - Certificates (C-103)** | `staff.cert@college.edu` | `password123` |
| **Staff - Student Section (C-104)** | `staff.stud@college.edu` | `password123` |
| **Staff - Administration (C-105)** | `staff.admn@college.edu` | `password123` |
| **Staff - Library (C-106)** | `staff.libr@college.edu` | `password123` |
| **Staff - no counter assigned** | `staff.none@college.edu` | `password123` |
| **Student (Rahul)** | `student1@college.edu` | `password123` |

*(The SQL seed in `database/qease_database.sql` now uses the same `@college.edu` accounts and `password123`.)*

The staff dashboard always shows the counter linked to the logged-in account (`counters.staff_id`); there is no default staff member.

---

## 7. How to Run

### Prerequisites
- **Java 21 LTS**
- **Node.js 18+ & npm**
- **MySQL 8.0+** (Optional: H2 in-memory mode is supported out of the box)

### Step 1: Database Setup (MySQL 8)
1. Open MySQL command line or MySQL Workbench:
```sql
mysql -u root -p < database/qease_database.sql
```
This creates the `qease_db` database, tables, constraints, indexes, and demo records.

### Step 2: Run Backend (Spring Boot)
1. Navigate to `backend/`:
```bash
cd backend
mvn spring-boot:run
```
*(Or use `./mvnw spring-boot:run`)*
2. The REST API will start on `http://localhost:8080`.

### Step 3: Run Frontend (React + Vite)
1. Open a new terminal and navigate to `frontend/`:
```bash
cd frontend
npm install
npm run dev
```
2. Open your browser and navigate to `http://localhost:5173`.

---

## 8. Automated Testing
Run the complete automated backend test suite:
```bash
cd backend
mvn test
```

Test coverage includes:
- JWT registration and authentication logic
- Queue token generation and sequential numbering
- Prevention of duplicate active tokens per student
- FIFO queue ordering and staff transitions (`CALLED` -> `SERVING` -> `COMPLETED`)
- Token cancellation and student skip operations

---

## 9. Troubleshooting & FAQ

- **Database Connection Refused**:
  If MySQL is not installed locally, Spring Boot's application properties can be pointed to in-memory H2 mode by enabling the test profile in `application.properties`:
  ```properties
  spring.datasource.url=jdbc:h2:mem:qease_db;MODE=MySQL
  ```
- **Port 8080 Already in Use**:
  Change `server.port=8081` in `application.properties` and update `target: 'http://localhost:8081'` in `frontend/vite.config.js`.

---

## 10. Future Enhancements
- WebSockets / STOMP protocol for instant zero-refresh screen synchronization.
- Digital counter display board / kiosk view for campus waiting lounges.
- SMS / Telegram bot notifications for campus gate reminders.
