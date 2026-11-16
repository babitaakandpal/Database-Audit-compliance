Database Audit & Compliance

About the Project

Database Audit & Compliance is a DBMS project developed to demonstrate database security, user authentication, authorization, and auditing.

The project uses a C++ backend with SQLite for database management and an HTML, CSS, and JavaScript frontend.

Objectives

- Implement user authentication and authorization.
- Maintain database audit records.
- Demonstrate secure database operations.
- Manage user access and permissions.

Technologies Used

- C++
- SQLite
- HTML
- CSS
- JavaScript

Project Modules

1. Authentication
2. Authorization
3. Database Management
4. Audit Management
5. User Operations

Project Structure

- "backend/" – C++ source code.
- "database/" – Database files.
- "frontend/" – User interface files.

How to Run

Refer to the build and run instructions below.

# Database Audit & Compliance

C++ backend (cpp-httplib + SQLite) + HTML/CSS/JS frontend.

## Build & run (Linux / macOS / WSL)
    sudo apt install g++ libsqlite3-dev        # Linux/WSL  (macOS: xcode-select --install)
    cd backend
    g++ -std=c++17 -O2 -o audit_server *.cpp -lsqlite3 -pthread
    ./audit_server
Open http://localhost:8080

## Demo accounts
admin / admin123   |   auditor / auditor123   |   user1 / user123
