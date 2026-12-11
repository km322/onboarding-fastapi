# 1.2. Implement task checkoff

Next, we'll add the ability to mark and unmark tasks as done.

## New API route: `PUT /api/task/{task_id}`

### Specification

Updates an existing Task by replacing all of its fields with the data from the request body, then returns the updated Task. If the request body is not a valid Task, returns a 422 error. If the ID in the request body doesn't match the ID in the URL, returns a 400 error. If no Task exists with the ID in the URL, returns a 404 error.

**Example Task in database:**

```json
{
  "title": "Part 1.2 backend",
  "description": "Implement the PUT /api/task/{task_id} route",
  "isChecked": false,
  "_id": "64ebc766fa1e11e2d987a8e9",
  "dateCreated": "2023-09-02T01:49:32.621000Z"
}
```

**Example request:**

`PUT /api/task/64ebc766fa1e11e2d987a8e9`

```json
{
  "_id": "64ebc766fa1e11e2d987a8e9",
  "title": "Part 1.2 backend update",
  "description": "Implement the PUT /api/task/{task_id} route update",
  "isChecked": true,
  "dateCreated": "2023-09-02T01:49:32.621Z"
}
```

**Example response:**

200

```json
{
  "title": "Part 1.2 backend update",
  "description": "Implement the PUT /api/task/{task_id} route update",
  "isChecked": true,
  "_id": "64ebc766fa1e11e2d987a8e9",
  "dateCreated": "2023-09-02T01:49:32.621000Z"
}
```

**Example error response** (if the request body had a different `_id`):

400

```json
{
  "detail": "Task ID in the request body does not match the URL"
}
```

<details>
<summary><strong>🤔 For new developers: POST and PUT</strong></summary>

_Note that we use `POST` requests to create Tasks and `PUT` requests to update them. This isn't strictly necessary (we could, say, use `POST` for everything), but it's a standard industry practice because it follows the original HTTP specification more closely. The main difference between the two methods is "[idempotence](https://developer.mozilla.org/en-US/docs/Glossary/Idempotent)"—`PUT` actions are expected to be idempotent, while `POST` actions are not._

</details>

<details>
<summary><strong>✅ Good practice: Limit user-modifiable fields</strong></summary>

_Here we just replace the entire Task object with the provided data, even the `dateCreated` field. We do this for simplicity, but in a real project, it might be advisable to limit which fields can be modified by a user request._

</details>

### Walkthrough

1. In `backend/src/task/exceptions.py`, add an error for the 400 case, so the file looks like this:

   ```python
   from src.exceptions import BadRequest, NotFound


   class TaskNotFound(NotFound):
       DETAIL = "Task not found"


   class TaskIdMismatch(BadRequest):
       DETAIL = "Task ID in the request body does not match the URL"
   ```

   Both classes build on the shared errors in `src/exceptions.py`: `NotFound` sets the status to 404, and `BadRequest` sets it to 400. `DETAIL` is the message that the frontend receives. When a route function runs `raise TaskIdMismatch()`, FastAPI stops the function right there and responds with a 400 status and this body:

   ```json
   { "detail": "Task ID in the request body does not match the URL" }
   ```

2. In `backend/src/task/service.py`, add `TaskUpdate` to the import from `src.task.schemas`. Then add this function below `get_by_id`:

   ```python
   async def update(
       database: AsyncDatabase[dict[str, Any]], task_id: str, data: TaskUpdate
   ) -> TaskResponse | None:
       """Replace the task with task_id and return it, or None if it does not exist."""
       if not ObjectId.is_valid(task_id):
           return None
       document = ...  # your code here
       return _to_response(document) if document else None
   ```

   `update` will replace a task in the database and return the new version.
   - The `ObjectId.is_valid` check comes first because MongoDB IDs have a fixed format. Without it, an ID like `abc` would crash with a 500 error instead of a 404.
   - `document` will hold the updated task from MongoDB, or `None` if no task has that ID.
   - The last line converts the document into a `TaskResponse`, or returns `None` so that the route can send a 404.

3. Replace the `...` with a call to [`find_one_and_replace()`](https://pymongo.readthedocs.io/en/stable/api/pymongo/asynchronous/collection.html#pymongo.asynchronous.collection.AsyncCollection.find_one_and_replace). It works like `find_one()` in `get_by_id`, with more arguments:

   ```python
   await _collection(database).find_one_and_replace(
       <filter>, <replacement>, return_document=ReturnDocument.AFTER
   )
   ```

   - `<filter>`: the same filter that `get_by_id` uses.
   - `<replacement>`: `data.model_dump()`, which turns the request body into a `dict`.
   - `return_document=ReturnDocument.AFTER` returns the task after the change instead of before it. Update the import at the top to `from pymongo import DESCENDING, ReturnDocument`.

4. In `backend/src/task/router.py`, update these two imports:

   ```python
   from src.task.exceptions import TaskIdMismatch, TaskNotFound
   from src.task.schemas import TaskCreate, TaskListResponse, TaskResponse, TaskUpdate
   ```

   Then add this route function below `create_task`:

   ```python
   @router.put("/task/{task_id}")
   async def update_task(task_id: str, data: TaskUpdate, database: Database) -> TaskResponse:
       """Replace the task with the ID in the URL with the request body and return it."""
       # your code here
   ```

   - `@router.put("/task/{task_id}")` tells FastAPI to call this function for `PUT /api/task/<some ID>`. The `{task_id}` part of the path becomes the `task_id` parameter.
   - `data: TaskUpdate` is the JSON request body. FastAPI checks it against the `TaskUpdate` schema before calling your function, and sends a 422 error by itself if a field is missing or has the wrong type. So you don't need to check the body yourself.
   - `-> TaskResponse` means FastAPI sends the returned task back as JSON with status 200.

5. Fill in `update_task`:
   1. If `data.id` (the `_id` in the request body) isn't equal to `task_id`, `raise TaskIdMismatch()`.
   2. Call `service.update` and return the result. If it returns `None`, `raise TaskNotFound()` instead. `get_task` does the same thing with `service.get_by_id`.

6. Test your implementation. Make sure your backend is running locally, then call the new route through Postman or run the following command with your own values filled in:

   ```shell
   curl -X "PUT" http://127.0.0.1:3001/api/task/<paste a Task ID from your database here> \
     -H "Content-Type: application/json" \
     -d '{"_id":"<the same ID>","title":"<Your title>","description":"<Your description>","isChecked":false,"dateCreated":"2023-10-01T00:00Z"}'
   ```

   If you're on Windows PowerShell and you get an error, try using `curl.exe` instead of just `curl`. This is necessary because on Windows, `curl` aliases to a different tool with different syntax than the `curl` command, unless you specify `curl.exe`.

   You should see the Task updated with its new data when you run `curl http://127.0.0.1:3001/api/tasks` and when you view the frontend Home page. Also check the errors: a different `_id` in the body should give a 400, a made-up ID (in both the URL and the body) a 404, and an empty title a 422.

7. Copy the skeleton code below into `frontend/src/api/tasks.ts`:
   ```typescript
   export async function updateTask(task: UpdateTaskRequest): Promise<APIResult<Task>> {
     try {
       // your code here
     } catch (error) {
       return handleAPIError(error);
     }
   }
   ```
8. Using the existing functions as guides, complete the implementation of `updateTask`.

## Update to component: `TaskItem`

### Specification

- When the user presses the `CheckButton`, call the `updateTask` function to flip the value of `isChecked` for this `TaskItem`'s `Task` object.
- Re-render the `TaskItem` when `updateTask` resolves to the updated `Task`.
  - If an error occurs, then display a Constellation `Dialog` component to the user with the error message.
- Prevent the user from pressing the `CheckButton` again until `updateTask` has resolved (this will require at least one additional state variable).

### Walkthrough

1. In `frontend/src/components/TaskItem.tsx`, add new state variables `task` and `isLoading` and a helper function `handleToggleCheck`:

   ```tsx
   import React, { useState } from "react"; // update this line
   // ...
   export function TaskItem({ task: initialTask }: TaskItemProps) {
     // update the previous line and add the following
     const [task, setTask] = useState<Task>(initialTask);
     const [isLoading, setLoading] = useState<boolean>(false);

     const handleToggleCheck = () => {
       // your code here
     };

     // ...
   }
   ```

2. Within `handleToggleCheck`, set `isLoading` to true (by calling `setLoading`—never assign directly to a state variable, because React will ignore it), then call the `updateTask` function (be sure to import it from `src/api/tasks`). Pass in the `task` state variable, with the value of `isChecked` flipped.
   <details>
   <summary><strong>🤔 For new developers: Spread syntax</strong></summary>

   _An easy way to do this is to use JavaScript's [spread syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax#spread_in_object_literals). You can write something like `{ ...task, isChecked: !task.isChecked }`. This is preferable because it's concise and it creates a (shallow) copy of `task`; we shouldn't modify `task` or any other props directly because that might cause unintended side effects._
   </details>

3. When `updateTask` resolves, call `setTask` with the new task from the response (or use the Constellation `Dialog` component to the user if it failed) and set `isLoading` back to false. See the `handleSubmit` function in `components/TaskForm.tsx` for an example of how to handle the result of a request (the request is `createTask` in that case) and display the `Dialog` with a state variable for an error message.
   <details>
   <summary><strong>🤔 For new developers: await or async</strong></summary>

   _If you make `handleToggleCheck` an `async` function, you can use `await` syntax instead of `then()`. There's no real difference here, so it's up to preference. Just stay consistent and don't mix the two syntaxes together._
   </details>
   <details>
   <summary><strong>❓ Hint: Where to call setLoading</strong></summary>

   _Make sure you call `setLoading(false)` **inside** the `.then()` block. If it's outside, then it will run immediately instead of after the response-handling code finishes._
   </details>

4. Pass two props to the `CheckButton`: `onPress` and `disabled`. We want `handleToggleCheck` to be called when the `CheckButton` is pressed, and we want the `CheckButton` to be disabled when `isLoading` is true.
   <details>
   <summary><strong>✅ Good practice: Organize helper functions together</strong></summary>

   _We could write the `onPress` handler function directly inside the JSX instead of storing it in a named variable. However, we'd recommend only doing that for super simple, one-line functions. Otherwise, it's generally a good practice to organize nontrivial helper functions like `handleToggleCheck` separately from our rendering code, to make them easier to find._
   </details>

5. Test your changes by checking and unchecking some tasks on the Home page. Make sure that each `TaskItem` updates its text color correctly and that after clicking the `CheckButton`, you can't click it again until the `TaskItem` has updated. To be extra sure, you can verify that the value of `isChecked` changes in mongosh. Also make sure it works as expected when you shut down your local backend (to simulate network unavailability).

## Commit to Git

Follow the same process as in [Part 1.1](./1-1-Task-list.md): stage your changes using `git add`, commit them using `git commit` with a descriptive message, and push them using `git push`.

| Previous                                           | Up           | Next                                              |
| -------------------------------------------------- | ------------ | ------------------------------------------------- |
| [1.1. Implement the task list](./1-1-Task-list.md) | [Part 1](./) | [1.3. Make a pull request](./1-3-Pull-request.md) |
