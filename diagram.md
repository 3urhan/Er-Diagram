```mermaid
erDiagram
    USERS {
        int id PK
        string name
        string email
        datetime created_at
    }
    DEPARTMENTS {
        int id PK
        string name
        string description
    }
    DESIGNATIONS {
        int id PK
        string title
        string description
    }
    EMPLOYEES {
        int id PK
        int department_id FK
        int designation_id FK
        string name
        string contact
        date join_date
    }
    SALARIES {
        int id PK
        int employee_id FK
        int created_by FK
        decimal amount
        date salary_date
    }
    ADVANCES {
        int id PK
        int employee_id FK
        int created_by FK
        decimal amount
        date advance_date
    }
    ATTENDANCE {
        int id PK
        int employee_id FK
        datetime check_in
        datetime check_out
        date attendance_date
    }
    OVERTIMES {
        int id PK
        int employee_id FK
        int hours
        date overtime_date
    }
    DAYBOOK {
        int id PK
        int salary_id FK
        decimal amount
        date entry_date
    }

    USERS ||--o{ SALARIES : "created_by"
    USERS ||--o{ ADVANCES : "created_by"
    DEPARTMENTS ||--o{ EMPLOYEES : "has"
    DESIGNATIONS ||--o{ EMPLOYEES : "has"
    EMPLOYEES ||--o{ ATTENDANCE : "has"
    EMPLOYEES ||--o{ OVERTIMES : "has"
    EMPLOYEES ||--o{ ADVANCES : "takes"
    EMPLOYEES ||--o{ SALARIES : "earns"
    SALARIES ||--o{ DAYBOOK : "posted_as"
```