# Translation Management System

## Overview
The **Translation Management System** is a Flask-based web application designed to **track, manage, and prioritize translations** of academic subjects across multiple **program versions, languages, and volumes**.

This system allows users to:
- **Manage academic programs and versions**
- **Track translation progress per subject-language pair**
- **Prioritize translation tasks** based on structured filtering
- **Handle localization** for program and subject names
- **Support multiple user roles** with different permissions

## Features
### **Translation Tracking & Status**
- Monitor the **current version and revision** of translations
- Support for **Provisional, Pending, In Progress, and Reviewed** statuses

### **Program & Version Management**
- Create and manage **academic programs and their versions**
- Assign **subjects to versions**, with an **ordered structure**

### **Multi-Language & Localization Support**
- Manage **independent languages** with localized names for **Programs and Subjects**
- Track **offered languages per program version**, even before translations exist

### **Volume-Based Prioritization**
- Organize **subjects into volumes** for structured translation requests
- Identify **high-priority subjects** needing urgent translation

### **Flexible Navigation & Search**
- **Hybrid navigation approach**:
  1. **Super Search Bar** for quick lookups
  2. **Multiple landing pages** for structured browsing
- Custom **filtering system** to find missing or outdated translations

### **User Roles & Permissions**
| **Role**               | **CRUD Permissions**              | **Translation Management**      |
|------------------------|----------------------------------|--------------------------------|
| **Admin**              | Full CRUD access to all data     | Full access to translations   |
| **Translator Coordinator** | Manage translations           | Can update translated versions |
| **Translator**         | Read-only for program structure  | Can update translation statuses |
| **Viewer**             | Read-only access                 | No translation editing        |

## Documentation

- **[Business Rules](https://github.com/funiber-edtech/translation-manager/wiki/Business-Rules)**
- **[Database Schema](https://github.com/funiber-edtech/translation-manager/wiki/Database-Schema)**
- **[System Architecture](https://github.com/funiber-edtech/translation-manager/wiki/System-Architecture)**
- **[Installation & Deployment](https://github.com/funiber-edtech/translation-manager/wiki/Installation-&-Deployment)**

## Contributing

ToDo

*Project maintained by [Salvador Banderas Rovira](https://github.com/ragart) for [Fundación Universitaria Iberoamericana (FUNIBER)](https://www.funiber.org/).*