# ZERO PAY — Banking Management System

**ZERO PAY** is a lightweight, relational database-driven banking management system built for the **CSE312: Database Management System Lab** course at **Daffodil International University (DIU)**. It provides secure admin and customer portals, full CRUD operations, automated balance tracking via SQL triggers and stored procedures, and real-time transaction logging.

---

## Key Features

### Admin Module
* **Authentication:** Admin Sign Up, Login, and Password Management.
* **Branch Management:** Add, search, and remove bank branches.
* **Employee Management:** Add, search, and remove employees assigned to specific branches.
* **Customer Management:** View customer details and update customer phone numbers.

### Customer (User) Module
* **Authentication:** Customer Sign Up (with branch selection) and Login using phone number and password.
* **Account Operations:** Check real-time balance, Deposit funds, Withdraw funds, and Send Money to other users.
* **Transaction History:** View the last transaction record.
* **Account Management:** Option to delete an account.

### Database & Security Features
* **Automated Balance Updates:** Uses SQL triggers and stored procedures to handle transactions and minimize manual errors.
* **Query Optimization:** Indexed primary and foreign keys (`Phone`, `Branch_ID`), optimized joins, and precompiled views.
* **Data Integrity & Security:** Enforced foreign key constraints, password hashing (MD5/SHA-256), and SQL injection prevention.

---

## Tech Stack & Tools

* **Language & UI:** Java, Java Swing
* **Database:** MySQL
* **Local Server:** XAMPP
* **IDE:** IntelliJ IDEA
* **Version Control:** Git & GitHub

---

## Database Schema

The relational database consists of five normalized core tables:

| Table | Attributes |
| :--- | :--- |
| **`Admin_Info`** | `Username` (PK), `Password` |
| **`Branch`** | `Branch_ID` (PK), `Branch_Name`, `Branch_Address` |
| **`Employee`** | `Employee_ID` (PK), `Employee_Name`, `Phone`, `Salary`, `Branch_ID` (FK) |
| **`Customer_Info`** | `Phone` (PK), `Full_Name`, `Email`, `Password`, `Branch_ID` (FK) |
| **`Accounts_Balance`** | `Phone` (FK), `Current_Balance`, `Transaction` |

---

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/zero-pay.git
   ```
2. **Set up the database:**
   * Start **Apache** and **MySQL** in **XAMPP**.
   * Open **phpMyAdmin** and create the `zero_pay` database.
   * Import the provided `.sql` schema file (including tables, triggers, and sample branches such as `101 - Branch_A`, `201 - Branch_B`, `301 - Branch_C`).
3. **Run the application:**
   * Open the project in **IntelliJ IDEA**.
   * Ensure the **MySQL Connector/J** JDBC driver is added to your project dependencies.
   * Update the database connection credentials (URL, username, password) in the Java database helper class.
   * Run the main application class to launch the **Zero Pay** Home Page.

---

## Limitations & Future Work

### Current Limitations
* Desktop-only interface (no mobile UI yet).
* No multi-currency support.
* Basic two-tier role system (Admin and User).

### Planned Enhancements
* Mobile application integration.
* Expanded role-based admin hierarchy.
* Real-time financial analytics dashboard.

---

## Team Members

Developed by students of the **Department of Computer Science and Engineering, Daffodil International University**:

| Name | Student ID |
| :--- | :--- |
| **Md. Abdul Alim Sarkar** | `0242310005101872` |
| **Ariful Islam** | `0242310005101610` |
| **Sharif Md Husain** | `0242310005101300` |
| **Rezaul Islam** | `0242310005101334` |
| **S M Masum** | `0242310005101570` |

**Supervisor:** Taslima Ferdaus Shuva, Assistant Professor, Dept. of CSE, DIU.