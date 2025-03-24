## 1. Overview
This document outlines the **business rules** governing the Translation Management System, defining **user roles, translation tracking, data constraints, and prioritization logic**.

## 2. User Roles & Permissions
The system has four **user roles**, each with different access levels:

| **Role**               | **CRUD Permissions**              | **Translation Management**      |
|------------------------|----------------------------------|--------------------------------|
| **Admin**              | Full CRUD access to all data     | Full access to translations   |
| **Translator Coordinator** | Manage translations           | Can update translated versions |
| **Translator**         | Read-only for program structure  | Can update translation statuses |
| **Viewer**             | Read-only access                 | No translation editing        |

### Additional Rules:
- **Admins can manage everything**, including user accounts.
- **Translator Coordinators can update translations** but **cannot edit the program structure** (Programs, Versions, Subjects, etc.).
- **Translators can only update translation statuses**, ensuring they **cannot modify core system data**.

## 3. Translation Status & Tracking
Each **Subject-Language** entry has a **translation status**, used for tracking workflow progression.

| **Status**        | **Description**                                |
|------------------|----------------------------------------------|
| **Provisional**   | Auto-generated (MT), requires review       |
| **Pending**       | Not yet translated                         |
| **In Progress**   | Currently being translated                |
| **Reviewed**      | Final translation completed               |

### Additional Rules:
- **A subject can have multiple translations** (one per language).
- **A translation’s status can only be updated by permitted roles**.
- **Filtering by translation status** is required in views to prioritize work.

## 4. Filtering & Prioritization Logic

### 4.1 Entry Points for Users
- **Hybrid Approach:**
  1. **Super Search Bar** → Allows quick lookup of **Programs, Versions, Subjects, Languages, Volumes**.
  2. **Landing Pages** → Structured access to:
     - **Programs** → View **all versions & subjects**.
     - **Versions** → View **available languages, subjects, and volumes**.
     - **Translations** → Manage translation progress per **subject-language**.
     - **Prioritization View** → Filters **subjects needing urgent translation**.

### 4.2 Custom Filtering Capabilities
Filters must allow:
- **Language-based filtering** (e.g., `pt_PT`, `es_ES`).
- **Volume selection** (e.g., **T01, T02, or all volumes**).
- **Translation status filtering** (e.g., **Pending, Provisional**).
- **Version comparison** (e.g., Show translations **behind the latest version**).

#### Example Use Case:
Find all subjects in `pt_PT` Volumes 1 & 2 where the translation is missing or outdated.

## 5. Data Constraints & Structure

### 5.1 Localized Names
- **Programs & Subjects** have **localized names** stored separately.
- **All language-dependent attributes reference the `languages` table** to ensure consistency.

### 5.2 Relationship Rules
- **A Program can have multiple Versions**.
- **A Version can have multiple Subjects** (with order tracking).
- **A Version can be offered in multiple Languages** (even if no Volumes exist yet).
- **A Volume belongs to a Program Version** (not a Language).
- **A Translation belongs to a Subject & Language** (tracking version/revision status).

## 6. Audit & Logging
- **Every translation update is logged** for tracking.
- **`timecreated` and `timemodified` timestamps** are included where relevant.

## 7. Next Steps
This document serves as the foundation for system implementation.  
Any additional constraints or refinements should be documented before proceeding.