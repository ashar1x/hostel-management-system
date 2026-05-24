# Hostel Management System

A desktop application for managing university hostel operations, built with Java Swing and MySQL. It has role-based dashboards for students, hostel managers, mess supervisors, maintenance staff, and accounts. Built as a fourth semester SDA (Software Design and Architecture) project with a clean layered architecture using MVC, DAO pattern, and domain modeling.

---

## What is this?

A fully functional hostel management system where different roles log in and see different things. Students can request rooms, submit complaints, apply for leave, and view their bills. Managers approve requests, assign complaints, impose penalties, and manage policies. The mess supervisor handles meal attendance and generates monthly bills. The accounts dashboard handles financial statements.

---

## Features

- Role-based login with five user types: Student, Manager, Mess Supervisor, Maintenance Staff, Accounts
- Room allocation and room change requests
- Complaint submission and assignment to maintenance staff
- Leave request and approval workflow
- Meal attendance tracking and monthly bill generation
- Penalty management
- Policy management
- Financial statements and food consumption reports
- MySQL database with a full schema

---

## Architecture

This project was specifically built around SDA principles:

- **MVC pattern** with separate controllers, domain models, and Swing UI views
- **DAO pattern** with a dedicated DAO class per entity (StudentDAO, RoomDAO, BillingDAO, etc.)
- **Domain model layer** with proper Java classes for all entities
- **Session management** for tracking the logged-in user across views
- **Navigation manager** for handling view transitions
- **DBConnection utility** as a singleton for database access

---

## How to Run

> Requires Java 8+ and MySQL.

**Database setup:**
```sql
-- Run schema.sql in MySQL Workbench or any MySQL client
source schema.sql;
```

**Update DB credentials in:**
```
src/hostel/util/DBConnection.java
```
Change the `URL`, `USER`, and `PASSWORD` to match your MySQL setup.

**Run in Eclipse:**
1. Open Eclipse and import the project: File → Import → Existing Projects into Workspace
2. Select the `Hostel_Management_System` folder
3. Right-click `Main.java` → Run As → Java Application

---

## Project Structure

```
src/hostel/
  controllers/
    AttendanceController.java
    AuthController.java
    BillingController.java
    ComplaintController.java
    LeaveController.java
    PenaltyController.java
    PolicyController.java
    ReportController.java
    RoomController.java
    StudentController.java

  dao/
    AttendanceDAO.java
    BillingDAO.java
    ComplaintDAO.java
    LeaveDAO.java
    PenaltyDAO.java
    PolicyDAO.java
    RoomDAO.java
    StaffDAO.java
    StudentDAO.java
    UserDAO.java

  domain/
    Student.java, Room.java, User.java
    Complaint.java, LeaveRequest.java
    MealAttendance.java, MessBill.java
    Penalty.java, Policy.java
    RoomAllocation.java, RoomChangeRequest.java
    FinancialStatement.java
    HostelManager.java, MessSupervisor.java, MaintenanceStaff.java

  ui/
    Main.java                        # entry point
    NavigationManager.java           # view transitions
    StudentDashboard.java
    ManagerDashboard.java
    MessDashboard.java
    StaffDashboard.java
    AccountsDashboard.java
    (+ all individual view files)

  util/
    DBConnection.java                # database singleton
    Session.java                     # logged-in user state

schema.sql                           # full MySQL schema
```

---

## Notes

Fourth semester SDA project. The point was to practice layered architecture so every layer has a clear responsibility: the UI just calls controllers, controllers call DAOs, DAOs talk to the database, and domain classes just hold data. It is a desktop app so there is no web server, everything runs locally against a MySQL instance.

---

## License

Feel free to use or learn from this. Credit appreciated but not required.
