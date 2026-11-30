# Presight User Directory — Runbook

How to set up, seed and run the app locally and with Docker, plus a short
summary of the design. The diagrams are in [ARCHITECTURE.md](ARCHITECTURE.md).

---

## 1. How to run

### Prerequisites
- **Node.js**: v20+ (tested on v22 and v24)
- **npm**: v9+
- **Docker & Docker Compose** (optional, for the containerised run)

---

### Option A: Run locally with npm

#### 1. Install dependencies
From the root folder (one install covers the client and the server):
```bash
npm install
```

#### 2. Seed the database
The database is SQLite (`server/data/presight.db`). Seed it with 3,000 users:
```bash
npm run seed
```
*(You can skip this: if the database is empty, the server seeds it on startup.)*

#### 3. Start the server and the client
```bash
npm run dev
```
- **React client**: [http://localhost:3000](http://localhost:3000)
- **Node API server**: [http://localhost:5001](http://localhost:5001)

Or run them in two terminals:
```bash
# Terminal 1: API server
npm run dev:server

# Terminal 2: React client
npm run dev:client
```

#### 4. Run the tests
```bash
npm test
```

---

### Option B: Run with Docker Compose

```bash
docker compose up --build
```

- **Client**: [http://localhost:3000](http://localhost:3000) (Nginx serves the app and passes `/api` to the server)
- **Server**: [http://localhost:5001](http://localhost:5001) (Express + SQLite, data kept in the `presight-data` volume)

To stop:
```bash
docker compose down
```

---

## 2. Architecture & Data Model

### SQLite schema (`server/src/db/schema.sql`)
Three tables: users, hobbies, and a join table linking them (many-to-many).

```sql
CREATE TABLE IF NOT EXISTS users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  avatar TEXT NOT NULL,
  first_name TEXT NOT NULL,
  last_name TEXT NOT NULL,
  age INTEGER NOT NULL CHECK (age > 0),
  nationality TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS hobbies (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL UNIQUE COLLATE NOCASE
);

CREATE TABLE IF NOT EXISTS user_hobbies (
  user_id INTEGER NOT NULL,
  hobby_id INTEGER NOT NULL,
  PRIMARY KEY (user_id, hobby_id),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (hobby_id) REFERENCES hobbies(id) ON DELETE CASCADE
);
```
Indexes are on the sort columns (`first_name`, `last_name`, `nationality`, `age`) and on both columns of `user_hobbies`.

### Performance choices
- **`better-sqlite3`**: a fast synchronous driver for a local SQLite file.
- **WAL mode**: reads are not blocked while a write is running.
- **Join table for hobbies**: "has all these hobbies" and hobby counts are fast indexed joins, not text parsing.

---

## 3. API & Filter Logic

### `GET /api/users`

| Parameter | Type | Description |
|---|---|---|
| `search` / `q` | string | Case-insensitive search on `first_name` and `last_name` |
| `nationalities` / `nat` | string | Comma-separated nationalities (**OR**) |
| `hobbies` / `hob` | string | Comma-separated hobbies (**AND**) |
| `sortField` / `sort` | string | `first_name`, `last_name`, `age` or `nationality` |
| `sortOrder` / `order` | string | `asc` or `desc` |
| `page` | number | Page number (default `1`) |
| `limit` | number | Page size (default `24`, max `100`) |

It returns `{ data, pagination, facets }`. Bad values return **400**.
Also: `GET /api/users/facets` (facets only) and `GET /api/health`.

### Filter logic
1. **Text search**:
   ```sql
   (u.first_name LIKE ? OR u.last_name LIKE ? OR (u.first_name || ' ' || u.last_name) LIKE ?)
   ```
2. **Nationalities (OR)**:
   ```sql
   u.nationality IN (?, ?, ...)
   ```
3. **Hobbies (AND)**, meaning users who have *all* selected hobbies:
   ```sql
   u.id IN (
     SELECT uh.user_id
     FROM user_hobbies uh
     JOIN hobbies h ON h.id = uh.hobby_id
     WHERE h.name IN (?, ?)
     GROUP BY uh.user_id
     HAVING COUNT(DISTINCT uh.hobby_id) = ?
   )
   ```
4. **Top 20 facets**: the top 20 hobbies and nationalities are counted on the **currently filtered users**, so they always match the results. Nationality counts leave out your own nationality picks, so you can still add more.
5. **Deterministic sorting**:
   ```sql
   ORDER BY u.<sortField> <ASC|DESC>, u.id ASC
   ```

---

## 4. Frontend Highlights

- **Stack**: React 19 + TypeScript + Vite + Tailwind CSS 4.
- **User card**:
  ```text
  |----------------------------------|
  | avatar      first_name+last_name |
  |             nationality      age |
  |                                  |
  |             (2 hobbies) (+n)     |
  |----------------------------------|
  ```
  - Shows up to 2 hobbies; the rest appear as `+n`, which opens a popover.
- **Virtualised infinite scroll**:
  - Built with `@tanstack/react-virtual`.
  - 1 column on mobile, 2 on tablet, 3 on desktop.
  - Loads the next page when you scroll near the end.
- **URL-synced state**: `q`, `nat`, `hob`, `sort` and `order` are kept in the URL, so reload, share and Back/Forward all work.
- **Loading, empty and error states**: skeleton cards while loading, "Clear all filters" when nothing matches, and "Try Again" on errors.

---

## 5. Evaluation Focus

### 1. Data persistence and API behaviour
- **Current approach**: normalised SQLite with WAL mode, foreign keys, cascade deletes and a seed inside one transaction.
- **Further scaling**: move to PostgreSQL with read replicas.

### 2. Filtering, sorting, pagination and top 20 counts
- **Filter rules**: hobbies are **AND**, nationalities are **OR**.
- **Facet counts**: they use the same `WHERE` filter as the list, so they match the results.
- **Determinism**: `id ASC` breaks ties, so pages never repeat or miss a user.
- **Bigger data**: SQLite `FTS5` or Elasticsearch / Meilisearch for search on millions of users.

### 3. Smooth infinite scrolling with virtualisation
- **Current approach**: `@tanstack/react-virtual` with measured rows, so only visible cards are in the page.
- **Optimisation**: `overscan: 5` prevents blank gaps during fast scrolling.

### 4. URL-synced state
- **Current approach**: a `useUrlFilters` hook keeps the filters in the URL, with no page reload.

### 5. Local and Docker setup
- **Current approach**: `npm install && npm run dev` locally, or one `docker compose up --build`, with an Nginx proxy and a persistent SQLite volume.
