# BookVerse - Library Portal: Complete Technical & Theoretical Documentation

> A full-stack Library Management System built with Java Servlets, JSP, MySQL, and vanilla JavaScript. This document covers every aspect of the project — architecture, database design, business logic, authentication, frontend, deployment, and theoretical foundations.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Technology Stack](#2-technology-stack)
3. [System Architecture](#3-system-architecture)
4. [Directory & File Structure](#4-directory--file-structure)
5. [Database Design](#5-database-design)
6. [Backend — Servlets & Routing](#6-backend--servlets--routing)
7. [Authentication & Authorization](#7-authentication--authorization)
8. [Business Logic & Workflows](#8-business-logic--workflows)
9. [Frontend — JSP Pages & UI](#9-frontend--jsp-pages--ui)
10. [JavaScript Interactivity](#10-javascript-interactivity)
11. [CSS & Design System](#11-css--design-system)
12. [Validation & Security](#12-validation--security)
13. [Theoretical Foundations](#13-theoretical-foundations)
14. [Deployment & Setup](#14-deployment--setup)
15. [Known Limitations & Future Scope](#15-known-limitations--future-scope)

---

## 1. Project Overview

**BookVerse (The Archive Co.)** is a web-based Library Portal that enables two categories of users — **Admins** and **Members** — to manage and interact with a library's book catalog, borrowing system, branch network, and user accounts.

**Core Purpose:**
- Admins manage books, members, branches, other admins, and oversee the borrow/return lifecycle.
- Members browse books, borrow them for configurable durations, request returns, and maintain a virtual ID card with their profile photo.

**Project Type:** Academic Mini Project — IT 3245 Web Programming Lab, MIT Bengaluru  
**Repository:** `https://github.com/priyansh1210/wp_project.git`

---

## 2. Technology Stack

### Backend
| Component | Technology | Version |
|---|---|---|
| Language | Java | JDK 21.0.10 |
| Web Framework | Jakarta Servlets | Servlet API 6.0 |
| Server Pages | JSP (JavaServer Pages) | — |
| Application Server | Apache Tomcat | 10.1.52 |
| Database | MySQL | 8.4.4 |
| JDBC Driver | MySQL Connector/J | Bundled in WEB-INF/lib |

### Frontend
| Component | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 (custom properties / variables) |
| Interactivity | Vanilla JavaScript (ES6) |
| Charts | HTML5 Canvas API (donut chart) |
| Icons | SVG (inline and image files) |

### Infrastructure
| Component | Detail |
|---|---|
| Version Control | Git + GitHub |
| OS Target | Windows 11 (development) |
| Session Management | Tomcat HTTP Sessions (30-min timeout) |

### Why This Stack?

**Java Servlets + JSP** were chosen because:
- They follow the **MVC (Model-View-Controller)** pattern natively — servlets act as controllers, JSPs as views, and Java classes (with JDBC) as the model layer.
- They run on Tomcat, a lightweight, widely-used servlet container that requires no heavyweight application server.
- JSP allows embedding Java directly in HTML, making server-side rendering straightforward for an academic project.

**MySQL** was chosen for its relational data model which naturally maps to entities like books, members, branches, and borrow transactions with clear foreign-key relationships.

**Vanilla JavaScript** (no React/Vue/Angular) keeps the frontend dependency-free and aligns with the course's focus on core web technologies.

---

## 3. System Architecture

### High-Level Architecture

```
┌──────────────────────────────────────────────────────────┐
│                      CLIENT (Browser)                    │
│  ┌─────────────┐  ┌──────────┐  ┌──────────────────┐    │
│  │  HTML / JSP  │  │  CSS     │  │  JavaScript      │    │
│  │  (rendered)  │  │  (style) │  │  (interactivity) │    │
│  └──────┬──────┘  └──────────┘  └──────────────────┘    │
│         │  HTTP Request (GET/POST)                       │
└─────────┼────────────────────────────────────────────────┘
          │
          ▼
┌──────────────────────────────────────────────────────────┐
│               APACHE TOMCAT 10.1 (Server)                │
│                                                          │
│  ┌─────────────────────────────────────────────────────┐ │
│  │              SERVLET CONTAINER                      │ │
│  │                                                     │ │
│  │  ┌───────────────┐    ┌──────────────────────────┐  │ │
│  │  │  web.xml       │    │  @WebServlet Annotations │  │ │
│  │  │  (config)      │    │  (URL mapping)           │  │ │
│  │  └───────────────┘    └──────────────────────────┘  │ │
│  │                                                     │ │
│  │  ┌───────────────────────────────────────────────┐  │ │
│  │  │         25 JAVA SERVLETS (Controllers)        │  │ │
│  │  │  • Auth (5)      • Books (4)                  │  │ │
│  │  │  • Members (3)   • Admins (3)                 │  │ │
│  │  │  • Branches (3)  • Borrow/Return (4)          │  │ │
│  │  │  • Password (3)                               │  │ │
│  │  └──────────────────────┬────────────────────────┘  │ │
│  │                         │ JDBC                       │ │
│  └─────────────────────────┼───────────────────────────┘ │
│                            │                              │
└────────────────────────────┼──────────────────────────────┘
                             │
                             ▼
                 ┌───────────────────────┐
                 │     MySQL 8.4         │
                 │  Database:            │
                 │  library_portal       │
                 │                       │
                 │  7 Tables:            │
                 │  • admin              │
                 │  • members            │
                 │  • books              │
                 │  • branches           │
                 │  • borrow_history     │
                 │  • deleted_members    │
                 │  • deleted_branches   │
                 └───────────────────────┘
```

### Request-Response Lifecycle

```
1. Browser sends HTTP request (GET/POST)
       │
2. Tomcat receives request, matches URL to @WebServlet annotation
       │
3. Servlet's doGet() or doPost() method executes:
       │
       ├── Reads session attributes (authentication check)
       ├── Reads request parameters (form data)
       ├── Opens JDBC connection via DBConnection utility
       ├── Executes SQL via PreparedStatement
       ├── Processes result set
       ├── Sets session/request attributes with data
       └── Redirects or forwards to JSP page
              │
4. JSP renders HTML using embedded Java (scriptlets/expressions)
       │
5. HTML response sent to browser
       │
6. Browser renders page, JavaScript adds interactivity
```

### Design Pattern: MVC (Model-View-Controller)

| Layer | Implementation | Files |
|---|---|---|
| **Model** | JDBC queries inside servlets + DBConnection utility | `DBConnection.java`, SQL in each servlet |
| **View** | JSP pages with embedded Java for dynamic content | `*.jsp` files |
| **Controller** | Java Servlets handling HTTP requests and routing | `*Servlet.java` files |

> **Note:** This project uses a simplified MVC where the model layer is not separated into distinct DAO (Data Access Object) classes. Each servlet contains its own SQL queries and database interaction logic directly. In a production system, a DAO layer would separate data access concerns.

---

## 4. Directory & File Structure

```
D:\WP_project\
├── tools\
│   ├── jdk-21.0.10\                     # Java Development Kit
│   ├── mysql-8.4.4\                      # MySQL Server
│   └── apache-tomcat-10.1.52\
│       └── webapps\
│           └── LibraryPortal\            # ← APPLICATION ROOT
│               │
│               ├── WEB-INF\
│               │   ├── web.xml                        # Deployment descriptor
│               │   ├── lib\
│               │   │   └── mysql-connector-j.jar      # JDBC driver
│               │   └── classes\com\library\servlets\   # Compiled servlets
│               │       ├── DBConnection.java           # DB utility
│               │       ├── AdminLoginServlet.java
│               │       ├── MemberLoginServlet.java
│               │       ├── AdminRegisterServlet.java
│               │       ├── MemberRegisterServlet.java
│               │       ├── LogoutServlet.java
│               │       ├── AddBookServlet.java
│               │       ├── UpdateBookServlet.java
│               │       ├── DeleteBookServlet.java
│               │       ├── BorrowBookServlet.java
│               │       ├── ReturnBookServlet.java
│               │       ├── ApproveReturnServlet.java
│               │       ├── RejectReturnServlet.java
│               │       ├── AddMemberServlet.java
│               │       ├── UpdateMemberServlet.java
│               │       ├── DeleteMemberServlet.java
│               │       ├── AddAdminServlet.java
│               │       ├── UpdateAdminServlet.java
│               │       ├── DeleteAdminServlet.java
│               │       ├── AddBranchServlet.java
│               │       ├── UpdateBranchServlet.java
│               │       ├── DeleteBranchServlet.java
│               │       ├── ChangeCredentialsServlet.java
│               │       ├── ForgotPasswordServlet.java
│               │       └── ResetPasswordServlet.java
│               │
│               ├── includes\
│               │   ├── adminSidebar.jsp      # Admin navigation sidebar
│               │   ├── memberSidebar.jsp     # Member navigation sidebar
│               │   ├── adminTopbar.jsp       # Admin header bar
│               │   ├── memberTopbar.jsp      # Member header bar
│               │   └── footer.jsp            # Shared footer
│               │
│               ├── css\
│               │   └── style.css             # Unified stylesheet (~2000+ lines)
│               │
│               ├── js\
│               │   └── main.js               # Client-side interactivity (~300+ lines)
│               │
│               ├── img\
│               │   ├── logo.svg              # Application logo
│               │   └── *.svg                 # UI icons
│               │
│               ├── sql\
│               │   └── schema_update.sql     # Database migration script
│               │
│               ├── login.jsp                 # Auth: Login page
│               ├── register.jsp              # Auth: Member registration
│               ├── forgotPassword.jsp        # Auth: Password recovery
│               ├── resetPassword.jsp         # Auth: Password reset
│               │
│               ├── adminHome.jsp             # Admin: Redirect → dashboard
│               ├── adminDashboard.jsp        # Admin: Stats + overdue list
│               ├── adminBooks.jsp            # Admin: Book CRUD
│               ├── adminUsers.jsp            # Admin: Member management
│               ├── adminAdmins.jsp           # Admin: Admin management
│               ├── adminBranches.jsp         # Admin: Branch management
│               ├── adminCatalog.jsp          # Admin: Borrow/return tracking
│               │
│               ├── memberHome.jsp            # Member: Redirect → dashboard
│               ├── memberDashboard.jsp       # Member: Personal stats
│               ├── memberBooks.jsp           # Member: Browse & borrow
│               ├── memberBorrows.jsp         # Member: Borrow history
│               └── memberProfile.jsp         # Member: Virtual ID card
│
├── .git\                                     # Git repository data
└── README.md                                 # Setup guide
```

---

## 5. Database Design

### Entity-Relationship Model

```
┌─────────────┐       ┌────────────────────┐       ┌─────────────┐
│    admin     │       │   borrow_history   │       │   members   │
├─────────────┤       ├────────────────────┤       ├─────────────┤
│ PK id       │       │ PK id              │       │ PK id       │
│ name        │       │ FK member_id ──────┼───────│ name        │
│ first_name  │       │ FK book_id ────────┼──┐    │ username    │
│ last_name   │       │ borrow_date        │  │    │ email       │
│ username    │       │ due_date           │  │    │ password    │
│ email       │       │ return_date        │  │    │ contact_no  │
│ password    │       │ status             │  │    │ profile_img │
│ contact_no  │       │ reject_message     │  │    │ image_type  │
│ created_at  │       └────────────────────┘  │    │ created_at  │
└──────┬──────┘                               │    └──────┬──────┘
       │                                      │           │
       │ added_by                              │           │
       ▼                                      │           ▼
┌─────────────┐       ┌─────────────┐    ┌────┴────┐  ┌──────────────────┐
│  branches   │       │  deleted_   │    │  books  │  │ deleted_members  │
├─────────────┤       │  branches   │    ├─────────┤  ├──────────────────┤
│ PK id       │       ├─────────────┤    │ PK id   │  │ PK id            │
│ name        │       │ PK id       │    │ title   │  │ member_id        │
│ contact_no  │       │ branch_id   │    │ author  │  │ name             │
│ location    │       │ name        │    │ isbn    │  │ email            │
│ FK added_by │       │ contact_no  │    │ genre   │  │ username         │
│ created_at  │       │ location    │    │ language│  │ reason           │
└─────────────┘       │ reason      │    │ quantity│  │ deleted_by_id    │
                      │ deleted_by  │    │available│  │ deleted_by_name  │
                      │ deleted_at  │    │ FK add  │  │ deleted_at       │
                      └─────────────┘    │created  │  └──────────────────┘
                                         └─────────┘
```

### Table Definitions

#### 5.1 `admin` — Administrator Accounts

| Column | Type | Constraints | Description |
|---|---|---|---|
| id | INT | PK, AUTO_INCREMENT | Unique admin ID |
| name | VARCHAR | NOT NULL | Full display name |
| first_name | VARCHAR | NOT NULL | First name |
| last_name | VARCHAR | NOT NULL | Last name |
| username | VARCHAR | UNIQUE, NOT NULL | Login username |
| email | VARCHAR | NOT NULL | Email address |
| password | VARCHAR | NOT NULL | Plaintext password |
| contact_no | VARCHAR | — | Phone number |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Registration time |

**Theoretical Note:** The admin table enforces entity integrity through its primary key and domain integrity through the UNIQUE constraint on username, preventing duplicate accounts.

#### 5.2 `members` — Library Member Accounts

| Column | Type | Constraints | Description |
|---|---|---|---|
| id | INT | PK, AUTO_INCREMENT | Unique member ID |
| name | VARCHAR | NOT NULL | Full display name |
| username | VARCHAR | UNIQUE, NOT NULL | Login username |
| email | VARCHAR | NOT NULL | Email address |
| password | VARCHAR | NOT NULL | Plaintext password |
| contact_no | VARCHAR | NOT NULL | Indian mobile (10 digits) |
| profile_image | LONGBLOB | — | Profile photo binary data |
| image_type | VARCHAR | — | MIME type (image/jpeg, etc.) |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Registration time |

**Theoretical Note:** Using LONGBLOB to store images directly in the database trades storage efficiency for simplicity — no file system management needed. In production, images would typically be stored in object storage (S3, etc.) with only a URL reference in the database.

#### 5.3 `books` — Library Catalog

| Column | Type | Constraints | Description |
|---|---|---|---|
| id | INT | PK, AUTO_INCREMENT | Unique book ID |
| title | VARCHAR | NOT NULL | Book title |
| author | VARCHAR | NOT NULL | Author name |
| isbn | VARCHAR | — | ISBN number |
| genre | VARCHAR | — | Book genre/category |
| language | VARCHAR | DEFAULT 'English' | Book language |
| quantity | INT | NOT NULL | Total copies owned |
| available | INT | NOT NULL | Copies currently available |
| added_by | INT | FK → admin.id | Admin who added |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Date added |

**Theoretical Note:** The `quantity` vs `available` split implements an **inventory tracking pattern**. `available = quantity - (active borrows)`. This denormalization avoids a COUNT query on borrow_history every time availability is checked, trading normalization purity for read performance.

#### 5.4 `branches` — Library Branch Locations

| Column | Type | Constraints | Description |
|---|---|---|---|
| id | INT | PK, AUTO_INCREMENT | Unique branch ID |
| name | VARCHAR | NOT NULL | Branch name |
| contact_no | VARCHAR | — | Branch phone |
| location | VARCHAR | — | Physical address |
| added_by | INT | FK → admin.id | Admin who added |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Date added |

#### 5.5 `borrow_history` — Book Transaction Log

| Column | Type | Constraints | Description |
|---|---|---|---|
| id | INT | PK, AUTO_INCREMENT | Transaction ID |
| member_id | INT | FK → members.id | Borrowing member |
| book_id | INT | FK → books.id | Borrowed book |
| borrow_date | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | When borrowed |
| due_date | TIMESTAMP | NOT NULL | Calculated deadline |
| return_date | TIMESTAMP | NULL | When actually returned |
| status | ENUM/VARCHAR | NOT NULL | BORROWED, RETURN_PENDING, RETURNED, REJECTED |
| reject_message | VARCHAR | NULL | Reason for rejection |

**Theoretical Note:** The status field implements a **finite state machine (FSM)**:

```
  BORROWED ──→ RETURN_PENDING ──→ RETURNED
                     │
                     └──→ REJECTED ──→ (member re-requests) ──→ RETURN_PENDING
```

This FSM ensures every borrow transaction follows a controlled lifecycle with clear state transitions.

#### 5.6 `deleted_members` — Member Deletion Audit Log

| Column | Type | Description |
|---|---|---|
| id | INT (PK) | Audit record ID |
| member_id | INT | Original member ID |
| name | VARCHAR | Member's name (snapshot) |
| email | VARCHAR | Member's email (snapshot) |
| username | VARCHAR | Member's username (snapshot) |
| reason | VARCHAR | Deletion reason (min 5 chars) |
| deleted_by_admin_id | INT | Admin who deleted |
| deleted_by_admin_name | VARCHAR | Admin's name |
| deleted_at | TIMESTAMP | Deletion timestamp |

#### 5.7 `deleted_branches` — Branch Deletion Audit Log

| Column | Type | Description |
|---|---|---|
| id | INT (PK) | Audit record ID |
| branch_id | INT | Original branch ID |
| name | VARCHAR | Branch name (snapshot) |
| contact_no | VARCHAR | Branch contact (snapshot) |
| location | VARCHAR | Branch location (snapshot) |
| reason | VARCHAR | Deletion reason (min 5 chars) |
| deleted_by_admin_id | INT | Admin who deleted |
| deleted_by_admin_name | VARCHAR | Admin's name |
| deleted_at | TIMESTAMP | Deletion timestamp |

**Theoretical Note on Audit Tables:** These implement a **hard delete with audit trail** pattern. Instead of soft deletes (adding an `is_deleted` flag), the actual record is removed from the source table and a snapshot is preserved in the audit table. This approach:
- Keeps the source tables clean (no filtering needed on queries).
- Preserves accountability (who deleted, why, when).
- Captures the state at deletion time (data snapshot), which wouldn't survive if the original record were simply flagged.

### Normalization Analysis

The database is in **Third Normal Form (3NF)**:
- **1NF:** All columns contain atomic values; no repeating groups.
- **2NF:** No partial dependencies — all non-key attributes depend on the full primary key (which is a single column in all tables).
- **3NF:** No transitive dependencies — e.g., `deleted_by_admin_name` in audit tables is technically a transitive dependency (admin_id → admin_name), but it's intentional: since the admin could be deleted later, the name is snapshotted.

---

## 6. Backend — Servlets & Routing

### Servlet Architecture

All 25 servlets reside in the `com.library.servlets` package and use annotation-based URL mapping (`@WebServlet`). Each servlet extends `HttpServlet` and overrides `doGet()` or `doPost()`.

### Complete Servlet Reference

#### 6.1 Authentication Servlets (5)

| Servlet | URL | Method | Purpose |
|---|---|---|---|
| `AdminLoginServlet` | `/AdminLoginServlet` | POST | Admin login via username/email + password |
| `MemberLoginServlet` | `/MemberLoginServlet` | POST | Member login via username/email + password |
| `AdminRegisterServlet` | `/AdminRegisterServlet` | POST | **DISABLED** — always returns error |
| `MemberRegisterServlet` | `/MemberRegisterServlet` | POST | Member self-registration with photo upload |
| `LogoutServlet` | `/LogoutServlet` | GET | Invalidates session, redirects to login |

**Login Flow (detailed):**
```
1. User submits username/email + password
2. Servlet queries: SELECT * FROM admin/members WHERE (username=? OR email=?) AND password=?
3. If match found:
   a. Creates HTTP session
   b. Sets attributes: adminId/memberId, adminName/memberName, adminEmail/memberEmail
   c. Redirects to adminHome.jsp / memberHome.jsp
4. If no match:
   a. Redirects to login.jsp?error=invalid
```

**Member Registration Flow:**
```
1. User fills form: name, username, email, password, contact, photo
2. Servlet validates:
   a. Photo file type (JPEG/PNG/WebP only)
   b. Photo file size (≤ 5MB)
   c. Username uniqueness (SQL check)
3. Reads photo as byte array via Part.getInputStream()
4. Inserts member record with photo BLOB
5. Creates session and redirects to memberHome.jsp
```

#### 6.2 Book Management Servlets (4)

| Servlet | URL | Method | Purpose |
|---|---|---|---|
| `AddBookServlet` | `/AddBookServlet` | POST | Add new book to catalog |
| `UpdateBookServlet` | `/UpdateBookServlet` | POST | Edit book details |
| `DeleteBookServlet` | `/DeleteBookServlet` | GET | Delete book (with restrictions) |
| `BorrowBookServlet` | `/BorrowBookServlet` | POST | Member borrows a book |

**Book Deletion Logic:**
```java
// Step 1: Check for active borrows
SELECT COUNT(*) FROM borrow_history WHERE book_id=? AND status='BORROWED'
// If count > 0 → BLOCK deletion ("Book has active borrows")

// Step 2: Check for ANY borrow history
SELECT COUNT(*) FROM borrow_history WHERE book_id=?
// If count > 0 → BLOCK deletion ("Book has borrow history")

// Step 3: Only if both checks pass → DELETE FROM books WHERE id=?
```

**Borrow Logic:**
```java
// 1. Read duration from form (1-30 days, default 14)
// 2. Check book availability: SELECT available FROM books WHERE id=?
// 3. If available > 0:
//    a. INSERT INTO borrow_history (member_id, book_id, due_date, status)
//       VALUES (?, ?, NOW() + INTERVAL ? DAY, 'BORROWED')
//    b. UPDATE books SET available = available - 1 WHERE id=?
// 4. Redirect back with success/error message
```

#### 6.3 Member Management Servlets (3)

| Servlet | URL | Method | Purpose |
|---|---|---|---|
| `AddMemberServlet` | `/AddMemberServlet` | POST | Admin creates member account |
| `UpdateMemberServlet` | `/UpdateMemberServlet` | POST | Admin edits member email & contact only |
| `DeleteMemberServlet` | `/DeleteMemberServlet` | POST | Delete member with reason + audit log |

**Member Deletion Safety Chain:**
```
1. Validate reason length ≥ 5 characters
2. Query active borrows: SELECT COUNT(*) FROM borrow_history
   WHERE member_id=? AND status='BORROWED'
3. If active borrows exist → BLOCK with error message
4. Snapshot member data → INSERT INTO deleted_members
5. DELETE FROM members WHERE id=?
6. Redirect with success message
```

#### 6.4 Admin Management Servlets (3)

| Servlet | URL | Method | Purpose |
|---|---|---|---|
| `AddAdminServlet` | `/AddAdminServlet` | POST | Existing admin creates new admin |
| `UpdateAdminServlet` | `/UpdateAdminServlet` | POST | Update admin details |
| `DeleteAdminServlet` | `/DeleteAdminServlet` | GET | Delete admin (with restrictions) |

**Admin Deletion Guards:**
- Cannot delete yourself (session adminId ≠ target id)
- Cannot delete the last admin (SELECT COUNT(*) FROM admin must be > 1)

#### 6.5 Branch Management Servlets (3)

| Servlet | URL | Method | Purpose |
|---|---|---|---|
| `AddBranchServlet` | `/AddBranchServlet` | POST | Add library branch |
| `UpdateBranchServlet` | `/UpdateBranchServlet` | POST | Edit branch details |
| `DeleteBranchServlet` | `/DeleteBranchServlet` | POST | Two-step deletion with audit |

**Two-Step Branch Deletion:**
```
Step 1: Admin provides reason (min 5 chars)
Step 2: Admin types exact branch name to confirm
Server: Compares typed name with DB record → must match exactly
If match: Snapshot → INSERT audit → DELETE branch
If mismatch: Error "Branch name does not match"
```

#### 6.6 Borrow/Return Flow Servlets (4)

| Servlet | URL | Method | Purpose |
|---|---|---|---|
| `ReturnBookServlet` | `/ReturnBookServlet` | POST | Member requests return (→ RETURN_PENDING) |
| `ApproveReturnServlet` | `/ApproveReturnServlet` | POST | Admin approves return (→ RETURNED) |
| `RejectReturnServlet` | `/RejectReturnServlet` | POST | Admin rejects with reason (→ REJECTED) |
| `ChangeCredentialsServlet` | `/ChangeCredentialsServlet` | POST | Change password for either role |

#### 6.7 Password Recovery Servlets (2 + Utility)

| Servlet | URL | Method | Purpose |
|---|---|---|---|
| `ForgotPasswordServlet` | `/ForgotPasswordServlet` | POST | Verify username exists |
| `ResetPasswordServlet` | `/ResetPasswordServlet` | POST | Set new password |
| `DBConnection` | — | Utility | Returns JDBC Connection object |

### DBConnection Utility

```java
public class DBConnection {
    public static Connection getConnection() throws Exception {
        Class.forName("com.mysql.cj.jdbc.Driver");
        return DriverManager.getConnection(
            "jdbc:mysql://localhost:3306/library_portal",
            "root", ""  // Hardcoded credentials
        );
    }
}
```

**Theoretical Note on JDBC:** Java Database Connectivity (JDBC) is a Java API that provides a standard interface for connecting to relational databases. The project uses:
- **DriverManager** — manages database drivers and creates connections
- **PreparedStatement** — precompiled SQL with parameter binding (prevents SQL injection)
- **ResultSet** — iterates over query results

---

## 7. Authentication & Authorization

### Session-Based Authentication

This project uses **HTTP session-based authentication**, which works as follows:

```
┌────────────┐                    ┌──────────────┐                ┌─────────┐
│   Browser   │                    │    Tomcat     │                │  MySQL  │
└─────┬──────┘                    └──────┬───────┘                └────┬────┘
      │                                  │                              │
      │  POST /AdminLoginServlet         │                              │
      │  (username, password)            │                              │
      ├─────────────────────────────────►│                              │
      │                                  │  SELECT * FROM admin         │
      │                                  │  WHERE username=? AND pass=? │
      │                                  ├─────────────────────────────►│
      │                                  │          Result              │
      │                                  │◄─────────────────────────────┤
      │                                  │                              │
      │                                  │  Create HttpSession          │
      │                                  │  Set: adminId, adminName     │
      │                                  │  Set: JSESSIONID cookie      │
      │  302 Redirect + Set-Cookie       │                              │
      │◄─────────────────────────────────┤                              │
      │                                  │                              │
      │  GET /adminDashboard.jsp         │                              │
      │  Cookie: JSESSIONID=abc123       │                              │
      ├─────────────────────────────────►│                              │
      │                                  │  Lookup session by ID        │
      │                                  │  Check: adminId exists?      │
      │                                  │  YES → Render page           │
      │  200 OK (HTML)                   │                              │
      │◄─────────────────────────────────┤                              │
```

### Session Attributes

| Attribute | Set By | Used By | Purpose |
|---|---|---|---|
| `adminId` | AdminLoginServlet | All admin pages/servlets | Identifies logged-in admin |
| `adminName` | AdminLoginServlet | Admin topbar, audit logs | Display name |
| `adminEmail` | AdminLoginServlet | Admin profile | Display email |
| `memberId` | MemberLoginServlet | All member pages/servlets | Identifies logged-in member |
| `memberName` | MemberLoginServlet | Member topbar | Display name |
| `memberEmail` | MemberLoginServlet | Member profile | Display email |
| `memberJoined` | MemberLoginServlet | Member profile/ID card | Registration date |

### Authorization Checks

Every protected page and servlet begins with:

```java
// Admin pages
HttpSession session = request.getSession(false);
if (session == null || session.getAttribute("adminId") == null) {
    response.sendRedirect("login.jsp?error=unauthorized");
    return;
}

// Member pages
if (session == null || session.getAttribute("memberId") == null) {
    response.sendRedirect("login.jsp?error=unauthorized");
    return;
}
```

### Session Configuration (web.xml)

```xml
<session-config>
    <session-timeout>30</session-timeout>  <!-- 30 minutes -->
</session-config>
```

### Role-Based Access Matrix

| Resource | Admin | Member | Unauthenticated |
|---|---|---|---|
| login.jsp | ✓ | ✓ | ✓ |
| register.jsp | ✗ | ✗ | ✓ (members only) |
| adminDashboard.jsp | ✓ | ✗ | ✗ |
| adminBooks.jsp | ✓ | ✗ | ✗ |
| adminUsers.jsp | ✓ | ✗ | ✗ |
| adminAdmins.jsp | ✓ | ✗ | ✗ |
| adminBranches.jsp | ✓ | ✗ | ✗ |
| adminCatalog.jsp | ✓ | ✗ | ✗ |
| memberDashboard.jsp | ✗ | ✓ | ✗ |
| memberBooks.jsp | ✗ | ✓ | ✗ |
| memberBorrows.jsp | ✗ | ✓ | ✗ |
| memberProfile.jsp | ✗ | ✓ | ✗ |

**Theoretical Note on Session-Based Auth:** HTTP is stateless — each request is independent. Sessions solve this by:
1. Server creates a session object with a unique ID (JSESSIONID).
2. Client receives the ID as a cookie.
3. Client sends the cookie with every subsequent request.
4. Server looks up the session by ID and retrieves stored attributes.

This is distinct from **token-based auth** (JWT), where the token itself contains the claims and is verified cryptographically without server-side storage.

---

## 8. Business Logic & Workflows

### 8.1 Complete Borrow/Return Lifecycle

This is the most complex workflow in the system:

```
                          ┌─────────────────┐
                          │  Member browses  │
                          │  memberBooks.jsp │
                          └────────┬────────┘
                                   │
                                   ▼
                          ┌─────────────────┐
                          │ Clicks "Borrow"  │
                          │ Selects 1-30 days│
                          └────────┬────────┘
                                   │
                                   ▼
                    ┌──────────────────────────────┐
                    │     BorrowBookServlet         │
                    │                              │
                    │  Check: available > 0?        │
                    │  YES:                        │
                    │   • INSERT borrow_history     │
                    │     status = 'BORROWED'       │
                    │     due_date = NOW + N days   │
                    │   • UPDATE books              │
                    │     available = available - 1  │
                    └──────────────┬───────────────┘
                                   │
                  ┌────────────────┼────────────────┐
                  │                │                 │
                  ▼                ▼                 ▼
          ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
          │   ON TIME     │ │   OVERDUE    │ │   Member     │
          │  (due_date    │ │ (due_date    │ │   requests   │
          │   in future)  │ │  < NOW())    │ │   return     │
          └──────┬───────┘ └──────┬───────┘ └──────┬───────┘
                 │                │                  │
                 │    (flagged on │admin dashboard)  │
                 │                │                  ▼
                 └────────────────┘         ┌──────────────────┐
                                           │ ReturnBookServlet  │
                                           │ status →           │
                                           │ 'RETURN_PENDING'   │
                                           └────────┬──────────┘
                                                    │
                                     ┌──────────────┴──────────────┐
                                     │                              │
                                     ▼                              ▼
                          ┌────────────────────┐       ┌────────────────────┐
                          │ ApproveReturnServlet│       │ RejectReturnServlet │
                          │                    │       │                    │
                          │ status → 'RETURNED'│       │ status → 'REJECTED'│
                          │ return_date = NOW() │       │ reject_message set │
                          │ available += 1      │       │                    │
                          └────────────────────┘       └─────────┬──────────┘
                                                                 │
                                                                 ▼
                                                        ┌──────────────────┐
                                                        │ Member sees      │
                                                        │ rejection reason │
                                                        │ Can "Request     │
                                                        │ Again" → loops   │
                                                        │ back to          │
                                                        │ RETURN_PENDING   │
                                                        └──────────────────┘
```

### 8.2 Overdue Detection

Overdue detection is **query-time** — there is no background job or cron. It's calculated dynamically:

```sql
-- Admin Dashboard: Get overdue borrowers
SELECT bh.*, m.name AS member_name, b.title AS book_title
FROM borrow_history bh
JOIN members m ON bh.member_id = m.id
JOIN books b ON bh.book_id = b.id
WHERE bh.status = 'BORROWED' AND bh.due_date < NOW()
```

**Theoretical Note:** This is a **pull-based** approach to event detection. The alternative would be a **push-based** approach using scheduled tasks (cron jobs) that scan for overdue books and set a flag. The pull-based approach is simpler but doesn't allow proactive notifications (e.g., email alerts).

### 8.3 Deletion Workflows with Audit Trail

**Member Deletion:**
```
Admin clicks Delete → Modal: "Enter reason (min 5 chars)"
    → Servlet checks: active borrows? → BLOCK if yes
    → Snapshot member data → INSERT deleted_members
    → DELETE FROM members WHERE id=?
    → Visible in "Deletion Log" tab on adminUsers.jsp
```

**Branch Deletion (Two-Step):**
```
Admin clicks Delete → Modal 1: "Enter reason (min 5 chars)"
    → Modal 2: "Type branch name to confirm: ______"
    → Servlet verifies: typed name == DB branch name?
    → If match: Snapshot → INSERT deleted_branches → DELETE branch
    → If mismatch: Error "name does not match"
```

### 8.4 Inventory Management

The `books.available` field is a **derived counter** maintained by triggers in the application layer:

| Event | Effect on `available` |
|---|---|
| Borrow a book | `available -= 1` |
| Return approved | `available += 1` |
| Return rejected | No change (book was never physically returned) |
| Book added | Set `available = quantity` |
| Book quantity updated | Recalculated based on new quantity |

### 8.5 Profile Photo System

```
Registration:
  1. User selects file (JPEG/PNG/WebP, max 5MB)
  2. Browser: File input → multipart form submission
  3. Servlet: Part.getInputStream() → byte[]
  4. Store: INSERT INTO members (..., profile_image, image_type) VALUES (..., ?, ?)

Rendering:
  1. JSP queries: SELECT profile_image, image_type FROM members WHERE id=?
  2. Convert: Base64.getEncoder().encodeToString(imageBytes)
  3. Render: <img src="data:${imageType};base64,${base64String}">
```

**Theoretical Note:** Base64 encoding increases the data size by ~33% but allows images to be embedded directly in HTML without requiring a separate image endpoint. For a small-scale application, this tradeoff is acceptable. In production, you'd use a dedicated image serving endpoint or a CDN.

---

## 9. Frontend — JSP Pages & UI

### Page Architecture

All pages follow a consistent layout using JSP includes:

```html
<%@ page ... %>
<html>
<head>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <%@ include file="includes/adminSidebar.jsp" %>   <!-- Navigation -->
    
    <div class="main-content">
        <%@ include file="includes/adminTopbar.jsp" %>  <!-- Header bar -->
        
        <div class="content-area">
            <!-- Page-specific content -->
            <!-- Embedded Java (scriptlets) for DB queries -->
            <!-- HTML tables, cards, modals -->
        </div>
        
        <%@ include file="includes/footer.jsp" %>       <!-- Footer -->
    </div>
    
    <script src="js/main.js"></script>
</body>
</html>
```

### Page-by-Page Breakdown

#### Authentication Pages

| Page | Purpose | Key Features |
|---|---|---|
| `login.jsp` | Dual-role login | Split-screen layout; role toggle (Admin/Member); error messages from URL params |
| `register.jsp` | Member registration | Photo upload preview; Indian mobile validation; username uniqueness check |
| `forgotPassword.jsp` | Recovery initiation | Username input; checks existence in both admin and members tables |
| `resetPassword.jsp` | Set new password | Password + confirm password; minimum 4 characters |

#### Admin Pages

| Page | Purpose | Key Features |
|---|---|---|
| `adminDashboard.jsp` | Overview & stats | Donut chart (borrowed vs returned); 4 stat cards; overdue borrowers table; recent activity |
| `adminBooks.jsp` | Book CRUD | Full table; genre filter tabs; add/edit/delete modals; view modal with details |
| `adminUsers.jsp` | Member management | Two tabs: Users + Deletion Log; edit modal (email & contact only); view modal with photo |
| `adminAdmins.jsp` | Admin management | Add/edit/delete admins; self-delete protection; last-admin protection |
| `adminBranches.jsp` | Branch management | Two tabs: Branches + Deletion Log; two-step delete (reason + name confirmation) |
| `adminCatalog.jsp` | Borrow oversight | Three tabs: Return Requests, Borrowed Books, Overdue; approve/reject modals |

#### Member Pages

| Page | Purpose | Key Features |
|---|---|---|
| `memberDashboard.jsp` | Personal stats | Stats cards (total/available/borrowed/history); recent activity table |
| `memberBooks.jsp` | Browse & borrow | Card grid layout; genre pills filter; search; borrow with day selector (1-30) |
| `memberBorrows.jsp` | My borrows | Two tabs: Currently Borrowed + History; return request button; rejection reason display |
| `memberProfile.jsp` | Virtual ID card | Photo display; member ID; name; registration date; personal details |

### JSP Scriptlet Pattern

Each JSP page contains embedded Java for database queries. Here's a simplified pattern:

```jsp
<%
    // 1. Authentication check
    HttpSession sess = request.getSession(false);
    if (sess == null || sess.getAttribute("adminId") == null) {
        response.sendRedirect("login.jsp");
        return;
    }
    
    // 2. Get session data
    int adminId = (int) sess.getAttribute("adminId");
    String adminName = (String) sess.getAttribute("adminName");
    
    // 3. Database queries
    Connection conn = DBConnection.getConnection();
    PreparedStatement ps = conn.prepareStatement("SELECT * FROM books ORDER BY created_at DESC");
    ResultSet rs = ps.executeQuery();
    
    // 4. Flash messages
    String success = request.getParameter("success");
    String error = request.getParameter("error");
%>

<!-- 5. HTML with embedded expressions -->
<% if (success != null) { %>
    <div class="alert alert-success"><%= success %></div>
<% } %>

<table>
    <% while (rs.next()) { %>
        <tr>
            <td><%= rs.getString("title") %></td>
            <td><%= rs.getString("author") %></td>
        </tr>
    <% } %>
</table>
```

**Theoretical Note on JSP:** JavaServer Pages combine HTML with Java code through several mechanisms:
- **Scriptlets** (`<% ... %>`) — executable Java code
- **Expressions** (`<%= ... %>`) — output a value
- **Directives** (`<%@ ... %>`) — page-level instructions (imports, includes)
- **Include directive** (`<%@ include file="..." %>`) — static inclusion at compile time

JSP pages are compiled into servlets by the container (Tomcat), so they have full access to the Servlet API.

### Modal System

The application uses a custom modal dialog system (no library):

```html
<!-- Trigger -->
<button onclick="openModal('editBookModal-<%= bookId %>')">Edit</button>

<!-- Modal -->
<div id="editBookModal-123" class="modal-overlay" style="display:none">
    <div class="modal">
        <div class="modal-header">
            <h3>Edit Book</h3>
            <button onclick="closeModal('editBookModal-123')">✕</button>
        </div>
        <form action="UpdateBookServlet" method="POST">
            <input type="hidden" name="id" value="123">
            <!-- form fields -->
            <button type="submit">Save</button>
        </form>
    </div>
</div>
```

### Tab Navigation System

Multi-tab pages use a CSS + JS tab system:

```html
<!-- Tab buttons -->
<div class="tab-buttons">
    <button class="tab-btn active" onclick="switchTab('users')">Users</button>
    <button class="tab-btn" onclick="switchTab('deletionLog')">Deletion Log</button>
</div>

<!-- Tab content -->
<div id="users-tab" class="tab-content active">...</div>
<div id="deletionLog-tab" class="tab-content" style="display:none">...</div>
```

---

## 10. JavaScript Interactivity

### `js/main.js` — Core Functions

#### Live Clock
```javascript
function updateClock() {
    const now = new Date();
    document.getElementById('clock').textContent = 
        now.toLocaleTimeString('en-US', { hour: '2-digit', minute: '2-digit' });
}
setInterval(updateClock, 30000); // Updates every 30 seconds
```

#### Table Search
```javascript
function searchTable(inputId, tableId) {
    const filter = document.getElementById(inputId).value.toLowerCase();
    const rows = document.querySelectorAll(`#${tableId} tbody tr`);
    rows.forEach(row => {
        const text = row.textContent.toLowerCase();
        row.style.display = text.includes(filter) ? '' : 'none';
    });
}
```

#### Modal Open/Close
```javascript
function openModal(modalId) {
    document.getElementById(modalId).style.display = 'flex';
}
function closeModal(modalId) {
    document.getElementById(modalId).style.display = 'none';
}
```

#### Genre Filtering (Member Books)
```javascript
function filterByGenre(genre) {
    const cards = document.querySelectorAll('.book-card');
    cards.forEach(card => {
        if (genre === 'All' || card.dataset.genre === genre) {
            card.style.display = '';
        } else {
            card.style.display = 'none';
        }
    });
}
```

#### Donut Chart (Admin Dashboard)
```javascript
function drawDonutChart(borrowed, returned) {
    const canvas = document.getElementById('borrowChart');
    const ctx = canvas.getContext('2d');
    const total = borrowed + returned;
    // Draw arcs for each segment using Canvas API
    // Borrowed: dark color, Returned: accent color
    // Center text shows total
}
```

#### Auto-Hide Alerts
```javascript
setTimeout(() => {
    document.querySelectorAll('.alert').forEach(el => {
        el.style.transition = 'opacity 0.5s';
        el.style.opacity = '0';
        setTimeout(() => el.remove(), 500);
    });
}, 5000); // Alerts disappear after 5 seconds
```

---

## 11. CSS & Design System

### Color Palette

```css
:root {
    --black: #000000;        /* Primary dark */
    --dark: #1a1a1a;         /* Sidebar, dark backgrounds */
    --gray: #666666;         /* Secondary text */
    --light-gray: #e0e0e0;  /* Borders, dividers */
    --white: #ffffff;        /* Page background, cards */
    --blue-accent: #2196F3;  /* Primary action color */
    --blue-border: #00bcd4;  /* Accent borders */
    --red: #e74c3c;          /* Danger, errors, delete */
    --green: #27ae60;        /* Success, available */
}
```

The design follows a **monochromatic black-and-white scheme** with blue accents for interactive elements and semantic colors (red for danger, green for success).

### Layout System

```
┌──────────────────────────────────────────────────────────┐
│                    BROWSER VIEWPORT                       │
│                                                          │
│  ┌────────────┬──────────────────────────────────────┐   │
│  │            │          TOPBAR (60px)                │   │
│  │            │  [Logo] [Page Title]    [Name] [Clock]│   │
│  │            ├──────────────────────────────────────┤   │
│  │  SIDEBAR   │                                      │   │
│  │  (200px)   │         CONTENT AREA                 │   │
│  │            │                                      │   │
│  │  Dashboard │    [Stats Cards]                     │   │
│  │  Catalog   │    [Data Tables]                     │   │
│  │  Books     │    [Book Cards Grid]                 │   │
│  │  Users     │    [Modals/Overlays]                 │   │
│  │  Admins    │                                      │   │
│  │  Branches  │                                      │   │
│  │  ────────  │                                      │   │
│  │  Logout    │                                      │   │
│  │            ├──────────────────────────────────────┤   │
│  │            │          FOOTER                       │   │
│  └────────────┴──────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────┘
```

### Component Classes

| Component | CSS Class | Purpose |
|---|---|---|
| Stat Card | `.stat-card` | Dashboard metric display |
| Data Table | `.data-table` | Tabular data with actions |
| Book Card | `.book-card` | Grid card for book browsing |
| Modal | `.modal-overlay`, `.modal` | Overlay dialog for forms |
| Tab Button | `.tab-btn`, `.tab-btn.active` | Tab navigation |
| Alert | `.alert-success`, `.alert-error` | Flash messages |
| Status Badge | `.status-available`, `.status-borrowed`, `.status-overdue` | Color-coded status |
| Filter Pill | `.genre-pill`, `.genre-pill.active` | Clickable filter tags |
| ID Card | `.id-card` | Virtual member ID card |
| Sidebar | `.sidebar` | Fixed navigation panel |
| Topbar | `.topbar` | Fixed header with clock |

### Responsive Considerations

The current design is optimized for desktop screens. The sidebar is fixed-width (200px) and the main content area fills the remaining space. No media queries are present for mobile responsiveness.

---

## 12. Validation & Security

### Input Validation Summary

| Field | Validation | Where |
|---|---|---|
| Username | Required, trimmed, unique | Registration servlet |
| Email | Required | Registration/login servlet |
| Password | Min 4 characters | Registration/reset servlet |
| Contact Number | 10 digits, starts with 6-9 (Indian format) | Client-side JS + servlet |
| Profile Photo | JPEG/PNG/WebP only, max 5MB | Registration servlet |
| Deletion Reason | Min 5 characters | Delete servlets |
| Rejection Message | Min 5 characters | RejectReturnServlet |
| Borrow Duration | 1-30 days, default 14 | BorrowBookServlet |
| Branch Name Confirm | Must exactly match DB record | DeleteBranchServlet |

### SQL Injection Prevention

All database queries use **PreparedStatement** with parameterized queries:

```java
// SAFE: Parameterized query
PreparedStatement ps = conn.prepareStatement(
    "SELECT * FROM members WHERE username = ? AND password = ?"
);
ps.setString(1, username);
ps.setString(2, password);
```

**Theoretical Note:** SQL injection occurs when user input is concatenated directly into SQL strings, allowing attackers to alter query logic. PreparedStatement prevents this by separating the SQL structure from the data — the database engine treats parameters as literal values, never as SQL code.

### Session Security

- **30-minute timeout:** Sessions expire after 30 minutes of inactivity.
- **Session invalidation:** `session.invalidate()` called on logout.
- **Server-side checks:** Every protected resource verifies session attributes before proceeding.
- **JSESSIONID cookie:** Managed by Tomcat's default session implementation.

### Security Limitations (Academic Context)

| Issue | Description | Production Fix |
|---|---|---|
| Plaintext Passwords | Passwords stored without hashing | Use bcrypt/scrypt/Argon2 |
| No CSRF Protection | Forms lack CSRF tokens | Add anti-CSRF tokens to all forms |
| Hardcoded DB Credentials | Connection string in source code | Use environment variables or config files |
| No HTTPS | Communication not encrypted | Deploy with TLS/SSL certificate |
| No Rate Limiting | No brute-force protection | Implement login attempt throttling |
| No XSS Escaping | User input rendered without HTML encoding | Use JSTL `<c:out>` or explicit escaping |
| No Content Security Policy | No CSP headers | Add CSP headers to prevent script injection |

---

## 13. Theoretical Foundations

### 13.1 Client-Server Architecture

This project follows the **client-server model**, one of the foundational patterns in distributed systems:

- **Client:** The web browser that sends HTTP requests and renders HTML responses.
- **Server:** Tomcat application server that processes requests, executes business logic, queries the database, and returns HTML.

The communication uses the **HTTP protocol** (HyperText Transfer Protocol), which is:
- **Stateless:** Each request is independent; the server doesn't inherently remember previous requests.
- **Request-Response:** Client initiates, server responds.
- **Text-based:** Headers and body are human-readable.

### 13.2 MVC Design Pattern

The **Model-View-Controller** pattern separates an application into three interconnected components:

```
User Interaction → Controller → Model → Controller → View → User
```

In this project:
- **Model:** Database tables + SQL queries (data layer)
- **View:** JSP pages (presentation layer)
- **Controller:** Java Servlets (logic layer)

**Benefits:**
- Separation of concerns — UI changes don't affect business logic
- Reusability — models can serve multiple views
- Testability — each layer can be tested independently

### 13.3 Relational Database Theory

The MySQL database implements concepts from **Codd's relational model**:

- **Relations (Tables):** Each table represents an entity type (admin, members, books).
- **Tuples (Rows):** Each row represents one instance of the entity.
- **Attributes (Columns):** Each column represents a property of the entity.
- **Primary Keys:** Unique identifiers for each tuple (all tables use auto-increment INT).
- **Foreign Keys:** References between tables (borrow_history.member_id → members.id).
- **Referential Integrity:** Foreign keys ensure that referenced records exist.

**ACID Properties:**
The system relies on MySQL's ACID guarantees:
- **Atomicity:** Each borrow/return operation completes fully or not at all.
- **Consistency:** Foreign keys and constraints maintain valid data states.
- **Isolation:** Concurrent users don't see partial updates.
- **Durability:** Committed transactions survive system crashes.

### 13.4 HTTP Methods (GET vs POST)

| Method | Used For | Characteristics |
|---|---|---|
| GET | Page navigation, data retrieval, logout, simple deletes | Idempotent, cacheable, params in URL |
| POST | Form submissions, data creation/modification | Non-idempotent, body contains data |

**In this project:**
- **GET:** Loading JSP pages, `LogoutServlet`, `DeleteBookServlet`, `DeleteAdminServlet`
- **POST:** All form submissions (login, register, add/edit/delete entities, borrow/return)

### 13.5 Session Management Theory

HTTP is inherently stateless. To maintain user identity across requests, this project uses **server-side sessions**:

```
1. User authenticates → Server creates Session object with unique ID
2. Server sends Set-Cookie: JSESSIONID=<id> header
3. Browser stores cookie, sends it with every request
4. Server looks up Session by cookie value
5. Session stores user data (adminId, memberName, etc.)
6. On logout → session.invalidate() → cookie becomes invalid
7. On timeout (30 min) → session auto-destroyed
```

**Alternative approaches (not used in this project):**
- **JWT (JSON Web Tokens):** Token-based, stateless, self-contained claims
- **OAuth 2.0:** Delegated authentication via third-party providers
- **Cookie-based tokens:** Custom tokens stored in cookies

### 13.6 JDBC & Database Connectivity

**JDBC (Java Database Connectivity)** is the standard Java API for relational database access:

```
Application Code
      │
      ▼
  JDBC API (java.sql.*)
      │
      ▼
  JDBC Driver (mysql-connector-j.jar)
      │
      ▼
  MySQL Server (localhost:3306)
      │
      ▼
  Database: library_portal
```

**Key JDBC Components Used:**
1. **DriverManager:** Manages database drivers, creates connections
2. **Connection:** Represents a database session
3. **PreparedStatement:** Precompiled SQL with parameter binding
4. **ResultSet:** Cursor for iterating query results

### 13.7 Servlet Lifecycle

```
1. LOADING: Tomcat finds servlet class (via @WebServlet or web.xml)
2. INSTANTIATION: new MyServlet() — one instance per servlet
3. INITIALIZATION: init() called once
4. REQUEST HANDLING: doGet()/doPost() called per request (multi-threaded)
5. DESTRUCTION: destroy() called on server shutdown
```

**Key Concept:** A single servlet instance handles all requests via multiple threads. This means instance variables are shared across requests — this project avoids instance variables, using only local variables within doGet/doPost.

### 13.8 Multipart Form Data

File uploads (profile photos) use `multipart/form-data` encoding:

```
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary

------WebKitFormBoundary
Content-Disposition: form-data; name="username"

john_doe
------WebKitFormBoundary
Content-Disposition: form-data; name="photo"; filename="profile.jpg"
Content-Type: image/jpeg

[binary image data]
------WebKitFormBoundary--
```

The `@MultipartConfig` annotation enables servlets to parse this format, and `request.getPart("photo")` retrieves the uploaded file.

### 13.9 Finite State Machine (FSM) — Borrow Status

The borrow lifecycle is modeled as a deterministic FSM:

```
States: {BORROWED, RETURN_PENDING, RETURNED, REJECTED}
Initial State: BORROWED
Accepting State: RETURNED

Transitions:
  (BORROWED, member_requests_return) → RETURN_PENDING
  (RETURN_PENDING, admin_approves)    → RETURNED
  (RETURN_PENDING, admin_rejects)     → REJECTED
  (REJECTED, member_requests_again)   → RETURN_PENDING
```

This FSM guarantees that:
- A book can only be returned through admin approval
- Rejected returns can be re-submitted
- No invalid state transitions are possible (enforced by servlet logic)

### 13.10 Audit Trail Pattern

The deletion audit tables implement a design pattern used in compliance-heavy systems:

**Purpose:** Non-repudiation — prove who did what, when, and why.

**Implementation:**
1. Before deleting a record, snapshot its key fields into an audit table.
2. Record the actor (admin ID + name), reason, and timestamp.
3. The audit record is immutable — no UPDATE or DELETE operations are provided for audit tables.

**Why snapshot instead of soft delete?**
- Soft delete: Add `is_deleted` flag. Record stays in original table. Simple but pollutes queries.
- Hard delete + audit: Record removed from source. Clean queries. Audit trail preserved separately.

---

## 14. Deployment & Setup

### Prerequisites

| Software | Version | Purpose |
|---|---|---|
| Java JDK | 21+ | Compile and run servlets |
| Apache Tomcat | 10.1.x | Servlet container |
| MySQL | 8.x | Database server |
| Git | Latest | Version control |

### Database Setup

```sql
-- 1. Create database
CREATE DATABASE library_portal;
USE library_portal;

-- 2. Create tables (7 tables as described in Section 5)
-- Execute the SQL schema from README.md or sql/schema_update.sql

-- 3. Seed first admin (required — self-registration is disabled)
INSERT INTO admin (name, first_name, last_name, username, email, password)
VALUES ('Administrator', 'Admin', 'User', 'admin', 'admin@library.com', 'admin123');
```

### Application Deployment

```
1. Copy LibraryPortal/ folder to:
   <TOMCAT_HOME>/webapps/LibraryPortal/

2. Ensure mysql-connector-j.jar is in:
   LibraryPortal/WEB-INF/lib/

3. Compile servlets (or use pre-compiled .class files):
   javac -cp "<TOMCAT_HOME>/lib/*" -d WEB-INF/classes/ WEB-INF/classes/com/library/servlets/*.java

4. Configure database connection in DBConnection.java:
   URL: jdbc:mysql://localhost:3306/library_portal
   User: root
   Password: (empty by default)
```

### Startup Sequence

```bash
# 1. Start MySQL
mysqld --console

# 2. Start Tomcat
<TOMCAT_HOME>/bin/startup.bat    # Windows
<TOMCAT_HOME>/bin/startup.sh     # Linux/Mac

# 3. Access application
# Browser: http://localhost:8080/LibraryPortal/login.jsp

# 4. Login with seeded admin
# Username: admin
# Password: admin123
```

### Port Configuration

| Service | Default Port | Config File |
|---|---|---|
| Tomcat HTTP | 8080 | `conf/server.xml` |
| MySQL | 3306 | `my.ini` / `my.cnf` |

---

## 15. Known Limitations & Future Scope

### Current Limitations

| # | Limitation | Impact | Severity |
|---|---|---|---|
| 1 | Plaintext password storage | Security vulnerability | High |
| 2 | Hardcoded database credentials | Not portable across environments | Medium |
| 3 | No CSRF protection | Vulnerable to cross-site request forgery | High |
| 4 | No XSS sanitization | User input rendered unsanitized in modals | High |
| 5 | No pagination | All records loaded in memory | Medium |
| 6 | No mobile responsiveness | Desktop-only layout | Low |
| 7 | No email notifications | Overdue alerts only visible on dashboard | Low |
| 8 | No search indexing | Table search is client-side string matching | Low |
| 9 | Images stored as BLOBs | Database bloat with many users | Medium |
| 10 | No connection pooling | New JDBC connection per request | Medium |

### Future Enhancements

1. **Password Hashing:** Implement bcrypt via jBCrypt library
2. **Connection Pooling:** Use HikariCP or Tomcat JDBC pool
3. **DAO Layer:** Separate SQL queries into Data Access Object classes
4. **Email Service:** JavaMail API for overdue notifications
5. **REST API:** Expose JSON endpoints for potential mobile app
6. **Responsive Design:** Add CSS media queries for mobile/tablet
7. **Pagination:** Server-side LIMIT/OFFSET queries
8. **File Storage:** Move images to file system or cloud storage
9. **Logging:** Add SLF4J/Logback for application logging
10. **Unit Tests:** JUnit tests for servlet logic

---

## Appendix A: Complete URL Routing Map

| URL Pattern | Servlet | HTTP Method | Auth Required |
|---|---|---|---|
| `/AdminLoginServlet` | AdminLoginServlet | POST | No |
| `/MemberLoginServlet` | MemberLoginServlet | POST | No |
| `/AdminRegisterServlet` | AdminRegisterServlet | POST | No (disabled) |
| `/MemberRegisterServlet` | MemberRegisterServlet | POST | No |
| `/LogoutServlet` | LogoutServlet | GET | Yes |
| `/AddBookServlet` | AddBookServlet | POST | Admin |
| `/UpdateBookServlet` | UpdateBookServlet | POST | Admin |
| `/DeleteBookServlet` | DeleteBookServlet | GET | Admin |
| `/BorrowBookServlet` | BorrowBookServlet | POST | Member |
| `/ReturnBookServlet` | ReturnBookServlet | POST | Member |
| `/ApproveReturnServlet` | ApproveReturnServlet | POST | Admin |
| `/RejectReturnServlet` | RejectReturnServlet | POST | Admin |
| `/AddMemberServlet` | AddMemberServlet | POST | Admin |
| `/UpdateMemberServlet` | UpdateMemberServlet | POST | Admin |
| `/DeleteMemberServlet` | DeleteMemberServlet | POST | Admin |
| `/AddAdminServlet` | AddAdminServlet | POST | Admin |
| `/UpdateAdminServlet` | UpdateAdminServlet | POST | Admin |
| `/DeleteAdminServlet` | DeleteAdminServlet | GET | Admin |
| `/AddBranchServlet` | AddBranchServlet | POST | Admin |
| `/UpdateBranchServlet` | UpdateBranchServlet | POST | Admin |
| `/DeleteBranchServlet` | DeleteBranchServlet | POST | Admin |
| `/ChangeCredentialsServlet` | ChangeCredentialsServlet | POST | Yes |
| `/ForgotPasswordServlet` | ForgotPasswordServlet | POST | No |
| `/ResetPasswordServlet` | ResetPasswordServlet | POST | No |

## Appendix B: Status Badge Color Coding

| Status | Color | CSS Class | Meaning |
|---|---|---|---|
| Available | Green (#27ae60) | `.status-available` | Book has copies available |
| Borrowed | Orange/Dark | `.status-borrowed` | Book currently borrowed |
| Overdue | Red (#e74c3c) | `.status-overdue` | Past due date |
| Return Pending | Blue (#2196F3) | `.status-pending` | Awaiting admin approval |
| Returned | Green | `.status-returned` | Successfully returned |
| Rejected | Red | `.status-rejected` | Return rejected by admin |

## Appendix C: Genre Categories

The system supports the following book genres (used for filtering):
Fiction, Non-Fiction, Science, Technology, History, Biography, Mystery, Romance, Fantasy, Horror, Self-Help, Philosophy, Poetry, Comics, Education, Other

---

*This documentation covers the complete technical and theoretical knowledge of the BookVerse Library Portal project. Every servlet, database table, UI component, business rule, and architectural decision has been documented for comprehensive understanding.*
