# System Architecture

## 1. Overview
This document describes the **architectural design** of the Translation Management System, including **technology stack, system components, deployment strategy, and interactions** between backend, frontend, and database.

## 2. Technology Stack

### **Backend**
- **Framework**: Flask
- **Database**: MySQL
- **ORM**: SQLAlchemy
- **Web Server**: Gunicorn
- **Containerization**: Docker

### **Frontend**
- **Interactivity**: HTMX
- **Templating Engine**: Jinja2
- **CSS Framework**: None (custom styling with Tailwind CSS if needed)

### **Deployment**
- **Reverse Proxy**: Nginx
- **Containerization**: Docker
- **Authentication**: Role-based access control (RBAC) using Flask sessions
- **Logging**: Translation updates and relevant actions
- **Database Migrations**: Flask-Migrate for schema changes

## 3. System Components

### **3.1 Backend - Flask API**
The **Flask backend** handles:
- **CRUD operations** for **Programs, Versions, Subjects, Languages, Volumes, and Translations**
- **Translation status updates** for subjects per language
- **Authentication & Role-based Access Control (RBAC)**
- **Data retrieval for the frontend (HTMX-powered views)**

### **3.2 Frontend - HTMX & Jinja2**
The **frontend** is **server-rendered** using **Jinja2 templates** with **HTMX** for interactivity.
- **HTMX for live filtering, in-place updates, and AJAX-style interactions**
- **Minimal JavaScript usage**
- **Server-driven UI updates instead of heavy frontend logic**

### **3.3 Database - MySQL**
- **Stores structured translation data** (Programs, Versions, Subjects, etc.)
- **Tracks translation progress** across languages and versions
- **Enforces constraints for data consistency**

## 4. System Architecture Diagram

```mermaid
graph TD;
    User -->|Requests| Nginx;
    Nginx -->|Forwards Requests| Flask;
    Flask -->|Database Queries| MySQL; 
    Flask -->|Returns Data| Nginx;
    Nginx -->|Renders| Frontend;
    Frontend -->|Interacts| HTMX;
    HTMX -->|Triggers| Flask;
    Flask -->|Updates| Database;
```

- **Users interact with the system via a web UI**
- **Requests are routed through Nginx** to the Flask backend
- **Flask processes requests, retrieves data from PostgreSQL, and returns responses**
- **HTMX handles UI updates without full-page reloads**

## 5. Deployment Strategy

### **5.1 Development Environment**
- **Local development uses MySQL**
- **Auto-reloading enabled for quick changes**
- **Database migrations managed via Flask-Migrate**

## 5.2 Production Deployment
- **Dockerized environment** with Flask, Gunicorn, and Nginx
- **MySQL as the primary database**
- **Logging enabled for translation updates**
- **RBAC authentication enforced via Flask sessions**

## 6. Authentication & Security
- **User accounts are manually created** (no self-registration)
- **RBAC enforces access control per role**
- **Sessions for authentication**
- **Minimal authentication complexity**

## 7. Next Steps
This document provides a high-level overview of the system’s architecture.
Any modifications or refinements should be documented before implementation.