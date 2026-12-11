# Backend tips and troubleshooting

You don't need this page to follow the guide. Come here when you're stuck or curious.

## Common errors

| What you see                                                           | What to do                                                                                                                                           |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Backend exits with `ServerSelectionTimeoutError`                       | MongoDB isn't running. Start it (see [Part 0.0](./part-0/0-0-Install.md#mongodb)), then run `make start` again.                                      |
| Backend exits with `validation errors for Config` and `Field required` | `backend/.env` is missing or incomplete. Compare it with [Part 0.2](./part-0/0-2-Clone.md#run-the-project).                                          |
| `Husky has not installed the required Git hooks`                       | Run `npm install` in the `frontend` folder, then try again.                                                                                          |
| VS Code underlines every backend import                                | Open the Command Palette, run "Python: Select Interpreter," and choose the one in `backend/.venv`.                                                   |
| `404` with `{"detail": "Not Found"}`                                   | FastAPI can't find the route. Check that the decorator's path doesn't start with `/api` (the router adds it) and that `main.py` includes the router. |
| `422`                                                                  | The request body doesn't match the schema. The response says which field is wrong.                                                                   |
| `500` with `{"detail": "Internal Server Error"}`                       | Read the error in the backend's terminal. A missing `await` is a common cause.                                                                       |

## Python for JavaScript developers

- **Type hints** like `task_id: str` work like TypeScript types. mypy checks them when you run `make lint-check`.
- **`await`**: calling an `async` function without `await` doesn't run it.
- **List comprehensions**: `[n * 2 for n in numbers]` is like `numbers.map((n) => n * 2)`. Use `async for` to loop over database results.
- **`id` vs. `_id`**: Pydantic field names can't start with `_`, so our schemas call the field `id` in Python and `_id` in JSON. In Python code, write `data.id`.
- **`model_dump()`** turns a schema object into a `dict`. `TaskUpdate` leaves out `id`, because MongoDB doesn't let you change a document's `_id`.

## Why store `assignee` as an ObjectId?

Each User's `_id` is an ObjectId, and MongoDB doesn't treat a string as equal to an ObjectId. Storing the same type keeps queries like `db.tasks.find({ assignee: ObjectId("...") })` working.

## Coming from Express?

| Express                                  | FastAPI                               |
| ---------------------------------------- | ------------------------------------- |
| `app.ts` + `server.ts`                   | `main.py` + `database.py`             |
| `util/validateEnv.ts`                    | `config.py`                           |
| `routes/task.ts` + `controllers/task.ts` | `task/router.py`                      |
| `validators/task.ts`                     | `task/schemas.py`                     |
| `models/task.ts`                         | `task/schemas.py` + `task/service.py` |
| `app.use(...)`                           | `app.include_router(...)`             |
| `npm install` / `npm start`              | `uv sync` / `make start`              |
