[README.md](https://github.com/user-attachments/files/29162081/README.md)
# Build a Student Database: Part 1

A PostgreSQL database modeling students, majors, and courses, paired with a Bash ETL script that loads the data from CSV source files. Built as part of freeCodeCamp's Relational Database certification.

## What This Demonstrates

- **Many-to-many relationship modeling**: majors and courses relate many-to-many (a major has multiple courses, a course can serve multiple majors), implemented through a `majors_courses` junction table with a composite primary key on `(major_id, course_id)`.
- **Idempotent data loading**: `insert_data.sh` checks whether a major or course already exists before inserting it, so the script can be re-run against the same CSV without creating duplicates, a pattern directly relevant to ETL jobs and data sync scripts that need to run repeatedly without side effects.
- **CSV-to-SQL pipeline**: parsing CSV rows in Bash with `IFS=","` and `read`, looping over records, and converting each row into the correct sequence of SQL inserts and lookups.
- **Handling incomplete or missing data**: students without a declared major are inserted with `major_id` set to `NULL` rather than failing or being skipped, and the schema's foreign key is nullable to support that case.
- **Header row and data validation**: the script explicitly skips the CSV header row (`if [[ $MAJOR != major ]]`) instead of assuming clean input.
- **Database resets for repeatable runs**: the script truncates all four tables before reloading, ensuring a clean, consistent state on every run, useful for CI pipelines or local dev resets.

## Schema Overview

| Table | Purpose | Key Relationships |
|---|---|---|
| `students` | Student records | References `majors` (nullable) |
| `majors` | List of available majors | Referenced by `students`, `majors_courses` |
| `courses` | List of available courses | Referenced by `majors_courses` |
| `majors_courses` | Junction table linking majors to their courses | Composite key: `(major_id, course_id)` |

`students.gpa` uses `numeric(2,1)` to store a precise single-decimal GPA value (e.g. `3.8`), and `gpa` is nullable to account for students without a recorded grade.

## Running This Project

1. Create the database from the schema: `psql -U your_username -f students.sql`
2. Run the load script against the CSV files: `./insert_data.sh`

The script truncates existing data in `students`, `majors`, `courses`, and `majors_courses` before reloading, so it's safe to re-run after editing the source CSVs.

## Course

Part of [freeCodeCamp's Relational Database Certification](https://www.freecodecamp.org/learn/relational-database/).
