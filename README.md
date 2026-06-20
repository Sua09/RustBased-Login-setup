# API Login Auth

A Rust-based REST API demonstrating authentication, role-based access control, task management, caching, validation, database migrations, and testing.

---

## Features

* JWT/Bearer token authentication
* Role-based authorization (Admin and Staff/User)
* Task management APIs
* Request validation
* Database migrations
* Seed data
* Cached task retrieval
* Unit and integration tests

---

## Project Structure

```text
src/
├── api/
├── handlers/
├── middleware/
├── models/
├── services/
├── state.rs
└── main.rs
```

---

## Prerequisites

Install the following:

* Rust (latest stable)
* Cargo
* PostgreSQL (or your configured database)
* SQLx CLI (if using SQLx migrations)

```bash
cargo install sqlx-cli --no-default-features --features postgres
```

---

## Environment Setup

Create a `.env` file in the project root.

```env
DATABASE_URL=postgres://username:password@localhost:5432/task_db
JWT_SECRET=super_secret_key
RUST_LOG=info
```

---

## Install Dependencies

```bash
cargo build
```

---

## Database Migration

Run all pending migrations:

```bash
sqlx migrate run
```

Verify migration status:

```bash
sqlx migrate info
```

---

## Seed Database

Seed the database with sample users and tasks.

```bash
cargo run --bin seed
```

If your project uses a custom seed command, replace the command above accordingly.

---

## Default Seeded Users

### Admin User

```json
{
  "email": "admin@example.com",
  "role": "admin",
  "token": "ADMIN_TOKEN"
}
```

### Staff User

```json
{
  "email": "jamesbond@example.com",
  "role": "staff",
  "token": "JAMES_BOND_TOKEN"
}
```

---

## Running the Application

Development mode:

```bash
cargo run
```

Or:

```bash
cargo watch -x run
```

The API will start on:

```text
http://localhost:8080
```

---

## API Authentication

Include the token in the Authorization header:

```http
Authorization: Bearer <TOKEN>
```

Example:

```http
Authorization: Bearer JAMES_BOND_TOKEN
```

---

## View My Tasks

### Request

```http
GET /tasks/view-my-tasks
Authorization: Bearer JAMES_BOND_TOKEN
```

### First Response

```json
{
  "user": {
    "email": "jamesbond@example.com",
    "role": "staff"
  },
  "tasks": [
    {
      "id": "...",
      "title": "...",
      "status": "todo",
      "priority": "high",
      "assigned_to": "jamesbond@example.com"
    },
    {
      "id": "...",
      "title": "...",
      "status": "todo",
      "priority": "medium",
      "assigned_to": "jamesbond@example.com"
    },
    {
      "id": "...",
      "title": "...",
      "status": "todo",
      "priority": "low",
      "assigned_to": "jamesbond@example.com"
    }
  ],
  "summary": {
    "total_assigned_tasks": 3
  },
  "cache": {
    "hit": false
  }
}
```

### Cached Response

Calling the same endpoint again should return:

```json
{
  "cache": {
    "hit": true
  }
}
```

indicating the result was served from cache.

---

## Validation

The API validates incoming requests.

Examples:

### Create Task

Required fields:

* title
* description
* priority
* assigned_to

Example validation response:

```json
{
  "error": "Validation failed",
  "details": {
    "title": "Title is required"
  }
}
```

---

## Running Tests

Run all tests:

```bash
cargo test
```

Run with output:

```bash
cargo test -- --nocapture
```

Run a specific test:

```bash
cargo test test_name
```



## Formatting

Check formatting:

```bash
cargo fmt --check
```

Format code:

```bash
cargo fmt
```

---


---

## Development Workflow

1. Update models and handlers.
2. Create migration.

```bash
sqlx migrate add create_new_feature
```

3. Run migrations.

```bash
sqlx migrate run
```

4. Seed data if needed.
5. Run tests.

```bash
cargo test
```

6. Start the server.

```bash
cargo run
```

---