# SweetMoney Backup and Restore System

This document details the SweetMoney backup and restoration system, covering the new unified JSON format, legacy SQL support, and the modular architecture implemented.

---

## 1. Overview

 The SweetMoney backup system is designed to be:

1.  **Database Agnostic**: Allows easy data migration between SQLite and PostgreSQL.
2.  **Schema-Safe**: Ensures only fields existing in the database are exported, preventing errors if the code (`models.py`) is ahead of applied migrations.
3.  **Smart Restoration**: Automatically resolves dependencies (e.g., creating Users before Family Members) to prevent referential integrity errors.

### Supported Backup Types

| Type | Format | Extension | Description | Database Compatibility | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Unified (Family)** | JSON | `.json` | Contains full data for a single family. Data-only format (no SQL schema). | **Universal** (SQLite ↔ PostgreSQL) | **Standard (Recommended)** |
| **Legacy (Full)** | SQL | `.sql` | Full PostgreSQL database dump (`pg_dump`). Contains PostgreSQL-specific syntax. | PostgreSQL only | Legacy / Admin Only |
| **SQLite (Full)** | SQLite3 | `.sqlite3` | Physical copy of the database file. | SQLite only (can migrate to PostgreSQL) | Legacy / Admin Only |

---

## 2. File Structure and Modules

The system resides in `finances/utils/` and is orchestrated by a main View.

### File Map

*   **Facade (Entry Point)**:
    *   `finances/utils/db_backup.py`: Centralizes all calls. Decides which specific function to call based on database type and backup request.

*   **Core Logic (New System)**:
    *   `finances/utils/db_utils_json.py`: Contains export and import logic for the unified JSON format. This is where schema safety and sorting intelligence reside.

*   **Database Specific Logic (Legacy/Full)**:
    *   `finances/utils/db_utils_pgsql.py`: Wrapper for PostgreSQL commands (`pg_dump`, `psql`).
    *   `finances/utils/db_utils_sqlite.py`: Functions for SQLite file copying.

*   **Utilities**:
    *   `finances/utils/db_utils_common.py`: File type and database engine detection.
    *   `finances/utils/db_sequence_utils.py`: PostgreSQL sequence reset utilities. **CRITICAL**: Prevents duplicate key errors after data import.

*   **Controllers (Views)**:
    *   `finances/views/views_backup.py`: HTTP endpoints to create, download, and restore backups.

---

## 3. Execution Flow

### 3.1. Backup Creation (Export)

**Endpoint**: `create_backup` in `views_backup.py`

1.  **Validation**: The system checks if the user belongs to a family.
2.  **Routing**: Calls `db_backup.create_database_backup(family_id=...)`.
3.  **Decision**:
    *   If `family_id` is provided (standard user flow):
        *   Calls `db_utils_json.create_family_json_backup`.
    *   If `family_id` is `None` (full admin backup):
        *   Checks current database (`get_database_engine`).
        *   If PostgreSQL: Calls `db_utils_pgsql.create_postgres_backup`.
        *   If SQLite: Calls `db_utils_sqlite.create_sqlite_backup`.

#### `create_family_json_backup` Details (`db_utils_json.py`)

This function is the heart of the new system.

*   **Schema Safety**: Uses the helper function `get_existing_field_names(model)` to query the database and discover which columns *actually exist*. This prevents fields defined in `models.py` but not yet migrated from breaking the backup.
*   **Isolation**: Filters all objects by `family_id`, ensuring only data for that family is exported.
*   **Serialization**: Generates a JSON with metadata (version, date) and the list of objects (`objects`).

### 3.2. Backup Restoration (Import)

**Endpoint**: `restore_backup` in `views_backup.py`

1.  **Upload**: The file is saved temporarily.
2.  **Detection**: `db_utils_common.detect_backup_type` analyzes the file.
    *   Returns `'json'` if it is the new SweetMoney format.
    *   Returns `'postgresql'` if it is a SQL dump.
    *   Returns `'sqlite'` if it is a SQLite binary.
3.  **Routing** (in order of priority):
    *   **If 'json'**: Calls `db_backup.restore_database_backup` -> `db_utils_json.restore_json_backup`.
        *   **Universal**: Works with ANY database (SQLite or PostgreSQL)
    *   **If 'sqlite' on PostgreSQL base**: Initiates migration flow (`db_restore_migration`).
    *   **If 'postgresql' (.sql) on SQLite base**: Blocks (error) - .sql files contain PostgreSQL-specific syntax.
    *   **Same type (PG->PG or SQLite->SQLite)**: Direct restore (transactional).

#### `restore_json_backup` Details (`db_utils_json.py`)

This function resolves dependency issues and validates family matching.

1.  **Read**: Loads the JSON and extracts metadata (family name, version).
2.  **Family Validation** (by NAME, not ID):
    *   Compares the backup family name with existing families in the database.
    *   **Same family**: Allows restore (even if IDs differ).
    *   **Different family**: Blocks restore with clear error message explaining options.
    *   **Why name, not ID?**: Family IDs can change between installations, but the name uniquely identifies the family.
3.  **Smart Sorting (`model_priority`)**:
    *   Defines a priority list: `['finances.family', 'auth.user', 'finances.customuser', 'finances.familymember', ...]`.
    *   Sorts the JSON objects based on this list. This ensures that `User` (dependency) is created before `FamilyMember` (dependent).
4.  **Cleanup**: Removes existing data for the target family before restore (if same family).
5.  **Load (`loaddata`)**: Uses Django's native command to load the *already sorted* objects.
6.  **Post-Processing**: Updates database sequences (in PostgreSQL) to avoid duplicate ID errors in the future.
    *   Uses `db_sequence_utils.reset_postgres_sequences()` to properly reset all sequences.
    *   **CRITICAL**: This step fixes the sequence values to prevent `IntegrityError: duplicate key value violates unique constraint` errors on subsequent inserts.

---

## 7. Key Functions Documentation

### `finances/utils/db_utils_json.py`

#### `create_family_json_backup(family_id)`
Generates the safe JSON backup.
*   **Input**: Family ID.
*   **Output**: Dictionary with file path, name, size, etc.
*   **Key Logic**: Iterates over core models (`Family`, `User`, `Member`, `Transaction`, etc.), serializes using `serialize_safely`, and compiles the final JSON.

#### `restore_json_backup(uploaded_file)`
Restores a JSON backup to any database (SQLite/PostgreSQL).
*   **Input**: File uploaded by the user.
*   **Output**: Operation result (success/error).
*   **Key Logic**: Sort objects -> Save temporary JSON -> Call `loaddata`.

#### `get_existing_field_names(model)`
*   **Purpose**: Database introspection.
*   **Return**: List of fields that physically exist in the table. Used to filter the serializer.

### `finances/utils/db_backup.py` (Facade)

#### `create_database_backup(family_id=None)`
Single entry point for creation.
*   Redirects to `create_family_json_backup` if `family_id` exists.
*   Redirects to native backup (SQL/File) if `family_id` is null.

#### `restore_database_backup(uploaded_file)`
Single entry point for generic restoration.
*   Detects the type.
*   If JSON: calls `restore_json_backup`.
*   If SQL/Binary: calls the engine-specific implementation (`restore_postgres_from_file` or `restore_sqlite_from_file`).

### `finances/views/views_backup.py`

#### `restore_backup(request)`
View that manages the upload and HTTP response logic.
*   Handles the **Automatic Migration** scenario (SQLite -> PostgreSQL).
*   Handles compatibility errors.
*   Triggers the appropriate restoration process.

### `finances/utils/db_sequence_utils.py`

#### `reset_postgres_sequences(app_label='finances')`
Resets all PostgreSQL sequences for a given app to the correct values.
*   **Input**: Django app label (default: 'finances')
*   **Output**: Dictionary with success status and count of sequences reset
*   **Key Logic**: Direct approach - queries all models, finds their sequences, and resets each to MAX(id) + 1
*   **Usage**: Automatically called after JSON restore, SQLite→PostgreSQL migration, and PostgreSQL .sql restore
*   **SQLite Note**: Not needed for SQLite - uses sqlite_sequence table which is preserved during backup/restore

#### `reset_all_postgres_sequences()`
Resets sequences for ALL installed Django apps.
*   **Usage**: Full database restore scenarios
*   **Returns**: Detailed results per app

#### `reset_sequence_for_table(table_name)`
Resets a single table's sequence to MAX(id) + 1.
*   **Usage**: Targeted fixes for specific sequence issues
*   **Example**: `reset_sequence_for_table('finances_period')`

---

## 5. Legacy Support (.sql)

The system maintains support for `.sql` files generated by `pg_dump` only for full system restores (Disaster Recovery).

*   **Identification**: Files ending in `.sql` or containing PostgreSQL headers are detected as `'postgresql'`.
*   **Flow**:
    *   If current database is PostgreSQL, the file is passed to `psql` via shell command (`db_utils_pgsql.restore_postgres_from_file`).
    *   **Warning**: This method wipes the ENTIRE database and recreates it. It is not family-isolated.

---

## 6. PostgreSQL Sequence Handling

### The Problem

When data is imported into PostgreSQL with explicit IDs (via `loaddata` or direct INSERT statements), the database's auto-increment sequences are **not automatically updated**. This causes a critical issue:

```
IntegrityError: duplicate key value violates unique constraint "finances_period_pkey"
DETAIL: Key (id)=(1) already exists.
```

This occurs because:
1. Data is imported with explicit IDs (e.g., Period with id=1)
2. PostgreSQL's sequence still thinks the next value should be 1
3. Next insert tries to use id=1 → **DUPLICATE KEY ERROR**

### The Solution

After ANY data import operation (JSON restore, SQLite→PostgreSQL migration), all sequences must be reset to `MAX(id) + 1`.

### Implementation

**Location**: `finances/utils/db_sequence_utils.py`

**Key Functions**:

| Function | Purpose | Usage |
|----------|---------|-------|
| `reset_postgres_sequences(app_label)` | Reset sequences for a specific app | Called after JSON restore |
| `reset_all_postgres_sequences()` | Reset sequences for ALL apps | Called after full DB restore |
| `reset_sequence_for_table(table_name)` | Reset a single table's sequence | Manual fix for specific issues |

**How It Works**:

1. Iterates through all models in the app using Django's ORM
2. For each model, checks if the corresponding sequence exists in `pg_sequences`
3. Queries the table for MAX(id) to get the highest used ID
4. Resets the sequence to MAX(id) + 1 using PostgreSQL's `setval()`
5. This approach is database-agnostic and doesn't rely on parsing SQL output

### Automatic Execution

The sequence reset is **automatically called** after ALL restore operations that could affect PostgreSQL sequences:
- ✅ JSON backup restore (`db_utils_json.restore_json_backup()`)
- ✅ SQLite→PostgreSQL migration (`db_restore_migration.restore_sqlite_backup_to_postgres()`)
- ✅ PostgreSQL .sql restore (`db_restore_pgsql_legacy.restore_postgres_sql_backup()`)

**Note**: SQLite restores are NOT affected by this issue and don't need sequence reset.

### Manual Execution

If sequences still get out of sync (rare), use the management command:

```bash
# Reset all sequences for the finances app
python manage.py reset_period_sequence

# Or use Django's built-in command (requires manual SQL execution)
python manage.py sqlsequencereset finances
```

---

## 8. Decision Diagram (Summary)

```mermaid
graph TD
    A[User Requests Backup] --> B{Has Family ID?}
    B -- Yes --> C[create_family_json_backup]
    C --> D[Generate Schema-Safe JSON]
    B -- No --> E{Current DB?}
    E -- PostgreSQL --> F[pg_dump .sql]
    E -- SQLite --> G[Copy .sqlite3]

    H[User Uploads Restore] --> I[Detect File Type]
    I -- .json --> J[restore_json_backup]
    J --> K[Sort Dependencies]
    K --> L[loaddata Django]
    I -- .sql --> M{Current DB = PG?}
    M -- Yes --> N[psql < file.sql]
    M -- No --> O[Error: Incompatible]
    I -- .sqlite3 --> P{Current DB?}
    P -- SQLite --> Q[Replace File]
    P -- PostgreSQL --> R[Migrate Data (SQLite->PG)]
```
