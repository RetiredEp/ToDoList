# ToDoList

A small server-rendered task list backed by PostgreSQL. Enter a task to add it to the shared list. Checking its box submits a deletion and removes the row from the database. Tasks persist across restarts.

## Run locally

Install Node.js, npm and PostgreSQL. Create a development database, connect to it and create the table used by [index.js](index.js):

```sql
CREATE TABLE tasks (
  id SERIAL PRIMARY KEY,
  task TEXT NOT NULL
);
```

Set the `pg.Client` connection details near the top of `index.js` for that database. The sample uses placeholders, localhost and port 5432. Keep real credentials in local environment variables when adapting the connection.

```sh
npm ci
node index.js
```

Open `http://localhost:3000`, add a task, refresh, then check its box. The list orders tasks by ascending ID. Checking a box permanently deletes the task.

## Request flow

| Request | Database action |
| --- | --- |
| `GET /` | Reads all rows and passes them to [the EJS template](views/index.ejs). |
| `POST /add` | Inserts the form's `task` field using a parameterized query. |
| `POST /delete` | Deletes the row matching the submitted `value` field. |

All visitors share the same list. The write handlers redirect before awaiting PostgreSQL, so a refresh can race a write. Empty submissions reach an undefined error variable. Await writes and handle invalid submissions before exposing the service beyond a local demo.
