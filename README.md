# TF.Tracker | Fitness Tracking Application

A collaborative college project that brings workout logging, fitness goals and personal progress tracking into a single web application. My primary responsibility was the relational database design, SQL implementation and database integration.

## Project overview

TF.Tracker allows users to create an account, record workouts, track body measurements and manage fitness goals. The application also includes an optional AI fitness assistant developed as part of the group project.

| Layer | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | PHP, PDO, PHP sessions |
| Database | SQL, MySQL / MariaDB |
| Development | XAMPP, phpMyAdmin, GitHub |

## My contribution — Database development

- Designed a relational schema consisting of nine tables organized around user-specific fitness data.
- Implemented primary and foreign keys, composite constraints, indexes and cascading deletion rules.
- Developed a stored generated column for automatic BMI calculation.
- Created SQL views for progress tracking, workout summaries and dashboard statistics.
- Developed and tested a seven-day workout history view as a follow-up enhancement.
- Resolved SQL collation compatibility issues between MySQL and MariaDB and assisted with local database integration and testing.

The frontend, PHP backend and AI assistant were collaborative project components, not solely my work.

## Database architecture

The `users` table is the central entity. User-specific records reference it directly or through their parent workout or routine. A shared exercise catalog avoids duplicating exercise definitions for every user.

```mermaid
erDiagram
    users ||--o| user_profiles : has
    users ||--o{ fitness_goals : sets
    users ||--o{ progress_logs : records
    users ||--o{ workouts : logs
    users ||--o{ workout_routines : plans
    workouts ||--o{ workout_sets : contains
    workout_routines ||--o{ routine_exercises : contains
    exercises ||--o{ workout_sets : identifies
    exercises ||--o{ routine_exercises : identifies
```

| Table | Responsibility |
|---|---|
| `users` | Account information and password hashes |
| `user_profiles` | Additional personal measurements and profile data |
| `fitness_goals` | Goals, target values and status |
| `progress_logs` | Dated measurements and calculated BMI |
| `workouts` | Completed workout sessions |
| `workout_sets` | Actual repetitions and lifted weight |
| `exercises` | Shared exercise catalog and muscle groups |
| `workout_routines` | Reusable workout plans |
| `routine_exercises` | Exercises and target sets/repetitions for each routine |

The schema separates planned workouts from completed activity. Profile and routine tables are available for future development; the original application documentation identifies them as not yet used by the website.

## SQL implementation highlights

### Automatic BMI calculation

BMI is calculated directly in the database rather than requiring the application to supply a calculated value.

```sql
bmi DECIMAL(8,2) GENERATED ALWAYS AS (
    ROUND(weight_kg / POW(NULLIF(height_cm, 0) / 100, 2), 2)
) STORED
```

The expression converts height from centimeters to meters, applies the BMI formula and rounds the result to two decimal places. MariaDB recalculates the stored value when its inputs change. This keeps the calculation consistent across applications using the database.

### Reusable SQL views

| View | Purpose | SQL techniques |
|---|---|---|
| `v_latest_progress` | Most recent measurements for each user | `ROW_NUMBER()`, `PARTITION BY`, ordering |
| `v_workout_summary` | Total sets, repetitions and workout volume | `LEFT JOIN`, `COUNT`, `SUM`, `COALESCE`, `GROUP BY` |
| `v_user_dashboard` | Latest measurements, workout count and active goals | Correlated subqueries and view reuse |

These views centralize data retrieval and calculation logic so the backend can request summarized information without repeating complex queries. For example:

```sql
SELECT * FROM v_workout_summary WHERE user_id = 1;
```

### Recent workout history — follow-up enhancement

A fourth view, `v_recent_workouts`, was developed and tested locally to retrieve workout dates, exercises and muscle groups for the last seven calendar days, including today. It joins `workouts`, `workout_sets` and `exercises` and removes duplicate exercise entries within each session.

```sql
CREATE VIEW v_recent_workouts AS
SELECT DISTINCT
    w.user_id,
    w.workout_id,
    DATE(w.workout_date) AS workout_day,
    w.workout_name,
    e.exercise_name,
    e.muscle_group
FROM workouts w
JOIN workout_sets s ON w.workout_id = s.workout_id
JOIN exercises e ON s.exercise_id = e.exercise_id
WHERE w.workout_date >= CURDATE() - INTERVAL 6 DAY
  AND w.workout_date < CURDATE() + INTERVAL 1 DAY;
```

This is a database-level enhancement. If the imported schema does not already include the view, execute the definition above in phpMyAdmin. Frontend and PHP integration remain to be completed or verified. The view returns logged exercises, not rest days; application queries must filter by the authenticated user's ID.

### Data integrity

- A composite primary key on `routine_exercises` prevents duplicate exercise assignments within a routine.
- A unique constraint on `(user_id, log_date)` limits progress records to one per user per day.
- Check constraints reject invalid measurements and set values.
- Cascading foreign keys remove dependent user records while preserving the shared exercise catalog.

## Running locally

Requirements: PHP 8.1+ with `pdo_mysql` and `curl`, and MySQL or MariaDB. XAMPP provides a convenient local environment.

1. Download or clone the complete application repository.
2. Start Apache and MySQL in XAMPP.
3. Place the project in `C:\xampp\htdocs\fitnessapplication`.
4. Open [phpMyAdmin](http://localhost/phpmyadmin/) and create `fitness_website` using `utf8mb4_unicode_ci`.
5. Import `fitness_website.sql` into the empty database.
6. Copy `api/config.example.php` to `api/config.php` and configure the local database connection. Default XAMPP installations typically use `root` with an empty password; this is for local development only.
7. Open [the application](http://localhost/fitnessapplication/) and register a test account.

Alternatively, if the repository includes `start-demo.bat`, the Windows launcher can initialize an empty database and serve the application on `http://localhost:8000/`. The optional AI assistant requires a private OpenAI API key configured locally. Never commit API keys or `api/config.php`.

## Database verification

The schema was imported and tested in MariaDB 10.4.32. Local testing included registration, login, database connectivity and recent workout retrieval. The following read-only queries demonstrate the database features:

```sql
SHOW FULL TABLES;
SHOW CREATE TABLE progress_logs;
SELECT * FROM v_latest_progress;
SELECT * FROM v_workout_summary;
SELECT * FROM v_user_dashboard;
```

If the recent workout view has been installed, it can also be tested with:

```sql
SELECT * FROM v_recent_workouts
WHERE user_id = 1
ORDER BY workout_day DESC;
```

Replace the example ID with a valid test user. The full group repository also documents an automated PHP test suite (`php tests/run-tests.php`), which should be run against a dedicated test database.

## Project takeaways

This project provided practical experience in relational modeling, SQL-based business logic, database constraints, reusable queries, troubleshooting and collaboration between database, backend and frontend developers.

TF.Tracker is an academic project intended for local demonstration, not a production-hosted application. BMI is a general screening measure rather than a medical diagnosis.
