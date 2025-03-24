# Database Schema

## 1. Overview
This document outlines the **database schema** for the Translation Management System, defining **entities, relationships, constraints, and indexing strategies**.

## 2. Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    PROGRAM {
        int id PK
        string name
    }
    PROGRAM_LOCALIZED_NAMES {
        int program_id FK
        int language_id FK
        string name
    }
    VERSION {
        int id PK
        int program_id FK
        int year
        timestamp timecreated
        timestamp timemodified
    }
    PROGRAM_VERSION_LANGUAGES {
        int version_id FK
        int language_id FK
    }
    LANGUAGE {
        int id PK
        string name
        string locale UK
    }
    SUBJECT {
        int id PK
        string name
    }
    SUBJECT_LOCALIZED_NAMES {
        int subject_id FK
        int language_id FK
        string name
    }
    PROGRAM_VERSION_SUBJECTS {
        int version_id FK
        int subject_id FK
        int order
    }
    VOLUME {
        int id PK
        int version_id FK
        int number
        timestamp timecreated
        timestamp timemodified
    }
    VOLUME_SUBJECTS {
        int volume_id FK
        int subject_id FK
    }
    TRANSLATION {
        int id PK
        int subject_id FK
        int language_id FK
        int version NULL
        int revision NULL
        string status
        timestamp timecreated
        timestamp timemodified
    }
    USER {
        int id PK
        string username UK
        string password_hash
        string role
        timestamp timecreated
        timestamp timemodified
    }

    PROGRAM ||--o{ VERSION : has
    PROGRAM_LOCALIZED_NAMES }o--|| PROGRAM : belongs_to
    PROGRAM_LOCALIZED_NAMES }o--|| LANGUAGE : in

    VERSION ||--o{ PROGRAM_VERSION_LANGUAGES : supports
    PROGRAM_VERSION_LANGUAGES }o--|| LANGUAGE : in

    VERSION ||--o{ PROGRAM_VERSION_SUBJECTS : contains
    PROGRAM_VERSION_SUBJECTS }o--|| SUBJECT : in

    SUBJECT_LOCALIZED_NAMES }o--|| SUBJECT : represents
    SUBJECT_LOCALIZED_NAMES }o--|| LANGUAGE : in

    VERSION ||--o{ VOLUME : has
    VOLUME_SUBJECTS }o--|| VOLUME : groups
    VOLUME_SUBJECTS }o--|| SUBJECT : contains

    SUBJECT ||--o{ TRANSLATION : has
    TRANSLATION }o--|| LANGUAGE : in

    USER }o--|| TRANSLATION : updates
```

## 3. Tables and Relationships

### 3.1 **Languages**
Stores all supported languages, referenced throughout the system.

```sql
CREATE TABLE languages (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT UNIQUE NOT NULL,
    locale TEXT UNIQUE NOT NULL
);
```

### 3.2 **Programs**
Stores academic programs.

```sql
CREATE TABLE programs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT UNIQUE NOT NULL
);
```

### 3.3 **Program Localized Names**
Stores localized names for programs.

```sql
CREATE TABLE program_localized_names (
    program_id INTEGER NOT NULL,
    language_id INTEGER NOT NULL,
    name TEXT NOT NULL,
    PRIMARY KEY (program_id, language_id),
    FOREIGN KEY (program_id) REFERENCES programs(id) ON DELETE CASCADE,
    FOREIGN KEY (language_id) REFERENCES languages(id) ON DELETE CASCADE
);
```

### 3.4 **Versions**
Represents a specific version of a program.

```sql
CREATE TABLE versions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    program_id INTEGER NOT NULL,
    year INTEGER NOT NULL,
    timecreated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    timemodified TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (program_id) REFERENCES programs(id) ON DELETE CASCADE
);
```

### 3.5 **Program Version Languages**
Tracks the languages a program version is offered in, even if no volumes exist.

```sql
CREATE TABLE program_version_languages (
    version_id INTEGER NOT NULL,
    language_id INTEGER NOT NULL,
    PRIMARY KEY (version_id, language_id),
    FOREIGN KEY (version_id) REFERENCES versions(id) ON DELETE CASCADE,
    FOREIGN KEY (language_id) REFERENCES languages(id) ON DELETE CASCADE
);
```

### 3.6 **Subjects**
Stores subjects, used across multiple versions.

```sql
CREATE TABLE subjects (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT UNIQUE NOT NULL
);
```

### 3.7 **Subject Localized Names**
Stores localized names for subjects.

```sql
CREATE TABLE languages (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT UNIQUE NOT NULL,
    locale TEXT UNIQUE NOT NULL
);
```

### 3.8 **Program Version Subjects**
Links subjects to program versions, with an **order field** to track their sequence.

```sql
CREATE TABLE program_version_subjects (
    version_id INTEGER NOT NULL,
    subject_id INTEGER NOT NULL,
    order INTEGER NOT NULL, -- Position within the program version
    PRIMARY KEY (version_id, subject_id),
    FOREIGN KEY (version_id) REFERENCES versions(id) ON DELETE CASCADE,
    FOREIGN KEY (subject_id) REFERENCES subjects(id) ON DELETE CASCADE
);
```

### 3.9 **Volumes**
Groups subjects within a program version.

```sql
CREATE TABLE volumes (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    version_id INTEGER NOT NULL,
    number INTEGER NOT NULL,
    timecreated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    timemodified TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (version_id) REFERENCES versions(id) ON DELETE CASCADE
);
```

### 3.10 **Volume Subjects**
Links subjects to volumes for structured translation.

```sql
CREATE TABLE volume_subjects (
    volume_id INTEGER NOT NULL,
    subject_id INTEGER NOT NULL,
    PRIMARY KEY (volume_id, subject_id),
    FOREIGN KEY (volume_id) REFERENCES volumes(id) ON DELETE CASCADE,
    FOREIGN KEY (subject_id) REFERENCES subjects(id) ON DELETE CASCADE
);
```

### 3.11 **Translations**
Tracks translation status for each subject-language pair.

```sql
CREATE TABLE translations (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    subject_id INTEGER NOT NULL,
    language_id INTEGER NOT NULL,
    version INTEGER DEFAULT NULL,
    revision INTEGER DEFAULT NULL,
    status TEXT NOT NULL CHECK (status IN ('Provisional', 'Pending', 'In Progress', 'Reviewed')),
    timecreated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    timemodified TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (subject_id) REFERENCES subjects(id) ON DELETE CASCADE,
    FOREIGN KEY (language_id) REFERENCES languages(id) ON DELETE CASCADE
);
```

### 3.12 **Users**
Manually created user accounts with role-based access.

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    role TEXT NOT NULL CHECK (role IN ('Admin', 'Translator Coordinator', 'Translator', 'Viewer')),
    timecreated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    timemodified TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

## 4. Indexing Strategy
Defines the indexes used to optimize **query performance**, including:
- **Index on `program_version_subjects (version_id, order)`** → Fast retrieval of ordered subjects.
- **Index on `translations (subject_id, language_id)`** → Quick lookup of translation status.
- **Index on `volume_subjects (volume_id, subject_id)`** → Efficient subject retrieval per volume.

## 5. Data Integrity & Constraints
Details constraints to ensure **data consistency**:
- **Foreign keys enforce relationships** (cascading deletions where appropriate).
- **CHECK constraints** on translation status (`Provisional, Pending, In Progress, Reviewed`).
- **Timestamps ensure tracking of data changes** (`timecreated`, `timemodified`).

## 6. Next Steps
This Database Schema serves as the foundation for implementation.
Any additional constraints or refinements should be documented before proceeding.