# 2.1. Add User objects

Let's add a simple "user account" system so we can implement task assignments later. This will be an extremely basic user implementation for the purpose of this guide.

## New schema: `User`

### Specification

The `User` schema should have the following fields:

- `name`: string, required, not empty
- `profilePictureURL`: string, optional

**Note:** In a real application, we would probably want some kind of image- or file-hosting service to store user profile pictures (such as Firebase Cloud Storage or AWS S3). For this guide, we'll just directly paste URLs when creating users.

### Walkthrough

1. Create a new folder `backend/src/user` with an empty `__init__.py` file, just like `backend/src/task`. All of the user code goes in this folder.
2. Create `backend/src/user/schemas.py` with the following skeleton:

   ```python
   from pydantic import BaseModel, Field


   class UserBase(BaseModel):
       """Fields that every user request and response has."""

       # your code here: name and profilePictureURL


   class UserCreate(UserBase):
       """Body of POST /api/user."""


   class UserResponse(UserBase):
       """A user as returned by the API."""

       # your code here: id
   ```

   These three classes describe a User's JSON in different situations:
   - `UserBase` holds the fields that every User has: `name` and `profilePictureURL`.
   - `UserCreate` describes the request body for creating a User. It inherits everything from `UserBase` and adds nothing, because the frontend doesn't send an ID.
   - `UserResponse` describes a User that the API sends back. It adds the `_id` that MongoDB generates.

   FastAPI uses these to check request bodies and build responses, the same way it uses `TaskCreate` and `TaskResponse`.

3. Fill in the fields, using `backend/src/task/schemas.py` as a guide. `name` works like `title` in `TaskBase`, `profilePictureURL` works like `description`, and `id` is the same as in `TaskResponse`.
4. Create a new file `frontend/src/api/users.ts`.
5. Use `api/tasks.ts` as a guide to define and export a `User` interface matching the `User` schema. (Remember to include the `_id` field.)
   1. Since User objects are simple enough to be directly encoded as JSON, we don't need to define a separate `UserJSON` interface and `parseUser` function.

## New API route: `POST /api/user`

### Specification

Creates a new User object in the database with the fields provided in the request body, then returns the new User. If the request body doesn't contain valid User data, returns a 422 error.

**Example request:**

`POST /api/user`

```json
{
  "name": "John Doe",
  "profilePictureURL": null
}
```

**Example response:**

201

```json
{
  "name": "John Doe",
  "profilePictureURL": null,
  "_id": "64ebc766fa1e11e2d987a8e9"
}
```

### Walkthrough

1. Create `backend/src/user/service.py` with the following code:

   ```python
   from typing import Any

   from pymongo.asynchronous.collection import AsyncCollection
   from pymongo.asynchronous.database import AsyncDatabase

   from src.user.schemas import UserCreate, UserResponse

   COLLECTION_NAME = "users"


   def _collection(database: AsyncDatabase[dict[str, Any]]) -> AsyncCollection[dict[str, Any]]:
       return database[COLLECTION_NAME]


   def _to_response(document: dict[str, Any]) -> UserResponse:
       """Convert a user document from MongoDB into a UserResponse."""
       document["_id"] = str(document["_id"])
       return UserResponse.model_validate(document)


   async def create(database: AsyncDatabase[dict[str, Any]], data: UserCreate) -> UserResponse:
       """Insert a new user and return it with its id."""
       # your code here
   ```

   This file holds the database queries for users, like `task/service.py` does for tasks.
   - `COLLECTION_NAME = "users"` stores users in their own MongoDB collection, separate from tasks.
   - `_collection` returns that collection, so every query can start with `_collection(database)`.
   - `_to_response` converts a document from MongoDB into a `UserResponse`. MongoDB stores `_id` as an ObjectId, so it's converted to a string first.
   - `create` will insert a new User and return it.

2. Fill in `create`. It's the same as `create` in `backend/src/task/service.py`, minus the two lines that set `dateCreated`.
3. Create `backend/src/user/router.py` with the following code:

   ```python
   from fastapi import APIRouter, status

   from src.database import Database
   from src.user import service
   from src.user.schemas import UserCreate, UserResponse

   router = APIRouter(prefix="/api", tags=["users"])


   @router.post("/user", status_code=status.HTTP_201_CREATED)
   async def create_user(data: UserCreate, database: Database) -> UserResponse:
       """Create a user from the request body and return it with a 201 status."""
       # your code here
   ```

   This file holds the routes for users.
   - `APIRouter(prefix="/api", ...)` adds `/api` to the start of every path in this file.
   - `@router.post("/user", status_code=status.HTTP_201_CREATED)` tells FastAPI to call `create_user` for `POST /api/user` and respond with status 201 (Created).
   - `data: UserCreate` is the request body. FastAPI checks it against `UserCreate` first and sends a 422 error if, for example, `name` is missing.

4. Fill in `create_user`. Use `create_task` in `backend/src/task/router.py` as a guide.
5. In `backend/src/main.py`, add the following code:

   ```python
   from src.task.router import router as task_router
   from src.user.router import router as user_router  # add this line

   # ...

   app.include_router(task_router)
   app.include_router(user_router)  # add this line
   ```

   `main.py` creates the app. `include_router` adds every route in `user/router.py` to it, the same way the task routes are added. Without this, FastAPI doesn't know about your new routes and returns a 404 for `/api/user`.

6. Test your implementation by using Postman, http://localhost:3001/docs, or running the following command a few times with different values:

   ```shell
   curl -X "POST" http://127.0.0.1:3001/api/user \
     -H "Content-Type: application/json" \
     -d '{"name":"<Some name>","profilePictureURL":"<Some URL to an image>"}'
   ```

   Feel free to use the example profile pictures that we've provided in the `frontend/public` folder. The URLs for these would be, for example, `/profile1.png` (including the leading slash). A request without a `name` should give a 422 error.

   You should be able to see your new users in mongosh:

   ```
   use todoList
   db.users.find()
   ```

**Note:** We won't implement user creation in the frontend, so there's no need for an API client function in `frontend/src/api/users.ts` which corresponds to this route.

## New API route: `GET /api/user/{user_id}`

### Specification

Returns the User object with the provided ID. If no such User exists in the database, returns a 404 error.

**Example request:**

`GET /api/user/64ebc766fa1e11e2d987a8e9`

**Example response:**

200

```json
{
  "name": "John Doe",
  "profilePictureURL": null,
  "_id": "64ebc766fa1e11e2d987a8e9"
}
```

### Walkthrough

1. In `backend/src/user/service.py`, add this import just above `from pymongo.asynchronous.collection import AsyncCollection`:

   ```python
   from bson import ObjectId
   ```

   Then add this function at the bottom of the file. It's the same as `get_by_id` in `backend/src/task/service.py`.

   ```python
   async def get_by_id(database: AsyncDatabase[dict[str, Any]], user_id: str) -> UserResponse | None:
       """Return the user with user_id, or None if there is none or the id is not valid."""
       if not ObjectId.is_valid(user_id):
           return None
       document = await _collection(database).find_one({"_id": ObjectId(user_id)})
       return _to_response(document) if document else None
   ```

   It looks up a User by ID:
   - `ObjectId.is_valid` returns `None` early for an ID that isn't in MongoDB's format, like `abc`.
   - `find_one` returns the matching document, or `None` if no User has that ID.
   - The last line converts the document into a `UserResponse`, or returns `None` so that the route can send a 404.

2. Create `backend/src/user/exceptions.py` with the following code:

   ```python
   from src.exceptions import NotFound


   class UserNotFound(NotFound):
       DETAIL = "User not found"
   ```

   `UserNotFound` builds on the shared `NotFound` error, which sets the status to 404. Raising `UserNotFound()` in a route stops the function and sends `{"detail": "User not found"}`.

3. In `backend/src/user/router.py`, add `from src.user.exceptions import UserNotFound` to the imports. Then add this route function and fill it in, using `get_task` in `backend/src/task/router.py` as a guide:

   ```python
   @router.get("/user/{user_id}")
   async def get_user(user_id: str, database: Database) -> UserResponse:
       """Return the user with the ID in the URL, or a 404 error if there is none."""
       # your code here
   ```

   FastAPI calls this function for `GET /api/user/<some ID>` and passes the ID from the URL as `user_id`. Like `get_task`, it should call the service, raise `UserNotFound()` if the result is `None`, and otherwise return the User.

4. Test your implementation by using Postman, http://localhost:3001/docs, or running the following command with some different IDs:
   ```shell
   curl http://127.0.0.1:3001/api/user/<id>
   ```
   Try a couple User IDs that you got from mongosh, as well as some Task IDs and some nonexistent IDs. Everything except the User IDs should give a 404 error.
5. In `frontend/src/api/users.ts`, add an API client function that makes requests to this route. Use `getTask` from `api/tasks.ts` as a guide.

## Update to schema: `Task`

### Specification

The `Task` schema should have the following additional fields:

- `assignee`: optional, the ID of a User
  - Requests send the ID as a string. An empty string means nobody is assigned, and an invalid ID gives a 422 error.
  - The database stores it as an ObjectId.
  - Responses replace it with the whole User object, or `null`.
  - For simplicity, we don't need to check whether the User exists.

### Walkthrough

1. In `backend/src/task/schemas.py`, update the imports at the top of the file:

   ```python
   from datetime import datetime

   from bson import ObjectId
   from pydantic import BaseModel, Field, field_validator

   from src.user.schemas import UserResponse
   ```

   - `ObjectId` lets us check whether a string is a valid MongoDB ID.
   - `field_validator` lets us add our own check to a field.
   - `UserResponse` describes the assigned User in task responses.

2. In the same file, add the `assignee` field and its validator to `TaskCreate`. `TaskUpdate` inherits from `TaskCreate`, so it gets them too.

   ```python
   class TaskCreate(TaskBase):
       """Body of POST /api/task."""

       assignee: str | None = None

       @field_validator("assignee")
       @classmethod
       def check_assignee(cls, assignee: str | None) -> str | None:
           if not assignee:
               return None
           if not ObjectId.is_valid(assignee):
               raise ValueError("assignee must be a MongoDB object ID")
           return assignee
   ```

   - `assignee: str | None = None` adds an optional field: the User's ID as a string, or nothing.
   - `@field_validator("assignee")` makes Pydantic run `check_assignee` on that field for every request body.
   - `if not assignee: return None` turns a missing or empty assignee into `None`. The frontend form sends `""` when the assignee field is blank.
   - If the ID isn't valid, `raise ValueError(...)` makes FastAPI send a 422 error with that message.
   - Otherwise, it returns the ID unchanged.

3. In the same file, add this line to the end of `TaskResponse`:

   ```python
       assignee: UserResponse | None = None
   ```

   This means responses include the whole assigned User (its `_id`, `name`, and `profilePictureURL`), or `null` if there isn't one.

4. In `backend/src/task/service.py`, add this function above `_to_response`:

   ```python
   def _to_document(data: TaskCreate) -> dict[str, Any]:
       """Convert a request body into a task document for MongoDB."""
       document = data.model_dump()
       if data.assignee:
           document["assignee"] = ObjectId(data.assignee)
       return document
   ```

   It turns the request body into a `dict` for MongoDB. `model_dump()` creates the `dict`, and then the assignee's ID is converted from a string into an ObjectId ([why?](../Backend-tips.md#why-store-assignee-as-an-objectid)). If there's no assignee, it stays `None`.

   Then use it in `create` and `update` (leave the `data.model_dump()` inside `_to_document` as is):

   ```python
   document = _to_document(data)  # in create
   ```

   ```python
   document = await _collection(database).find_one_and_replace(  # in update
       {"_id": ObjectId(task_id)}, _to_document(data), return_document=ReturnDocument.AFTER
   )
   ```

5. In the same file, add `from src.user import service as user_service` to the imports, and replace `_to_response` with this skeleton:

   ```python
   async def _to_response(
       database: AsyncDatabase[dict[str, Any]], document: dict[str, Any]
   ) -> TaskResponse:
       """Convert a task document from MongoDB into a TaskResponse, with its assignee."""
       document["_id"] = str(document["_id"])
       # your code here
       return TaskResponse.model_validate(document)
   ```

   `_to_response` runs for every task that the API returns, so it's the one place to swap the assignee's ID for the full User. This is called **populating** the field.
   - It's now `async` and takes `database`, because looking up the User is a database query.
   - The first line converts the task's `_id` to a string, as before.
   - The last line converts the finished document into a `TaskResponse`.

6. Fill in `_to_response`. If the task has an assignee, replace `document["assignee"]` with the User from `user_service.get_by_id`.
   - Read it with `document.get("assignee")`, since older tasks don't have this field.
   - `get_by_id` expects a string, so pass it `str(...)` of the assignee.
   - Don't forget to `await` it.

7. `_to_response` is now `async` and needs the database, so update every call to it in `create`, `get_all`, `get_by_id`, and `update`. For example:

   ```python
   return await _to_response(database, document) if document else None
   ```

   In `get_all`, write `await _to_response(database, document)` inside the list. Run `make lint-check` in `backend` to find any calls you missed.

   <details>
   <summary><strong>🤔 For new developers: Populating objects</strong></summary>

   _Populating sub-objects isn't always necessary; it depends on your specific needs for each API route. In our case, User objects are very small, so it's convenient to just always include the assigned User within a Task—then we won't need to send a separate request to retrieve the User itself._
   </details>

8. Test your changes with a User ID from earlier:

   ```shell
   curl -X "POST" http://127.0.0.1:3001/api/task \
     -H "Content-Type: application/json" \
     -d '{"title":"Assigned task","assignee":"<a User ID>"}'
   ```

   The response, and `curl http://127.0.0.1:3001/api/tasks`, should include the whole User object as `assignee`. Also check that `"assignee":""` gives `"assignee": null` and `"assignee":"abc"` gives a 422 error.

9. In `frontend/src/api/tasks.ts`, add the following field to both the `Task` and `TaskJSON` interfaces:
   ```typescript
   assignee?: User;
   ```
   where `User` is imported from `api/users.ts`. The backend sends `null` when nobody is assigned, so use optional chaining like `task.assignee?._id`.
10. In the same file, add the following field to `CreateTaskRequest` and `UpdateTaskRequest`:
    ```typescript
    assignee?: string;
    ```
    This is a string instead of a `User` because we only want to send the ID, not the entire User object.
11. Update the `parseTask` function to include the assignee.
12. TypeScript will now report an error in `TaskItem.tsx`, where you call `updateTask`. Fix it by passing `assignee: task.assignee?._id`. (Don't leave the assignee out, or checking off a task will unassign it.)

<details open>
<summary><strong>⚠️ Caution: Updating schemas</strong></summary>

_Whenever you add a field to an object, add it to every schema that needs it. Here, that's `TaskCreate` (and through it, `TaskUpdate`) and `TaskResponse`. Pydantic silently ignores fields that aren't in a schema. Don't forget to do this in your real projects!_

</details>

## Commit to Git

Remember to add, commit, and push your changes!

| Previous                                         | Up           | Next                                                        |
| ------------------------------------------------ | ------------ | ----------------------------------------------------------- |
| [2.0. Prepare for development](./2-0-Prepare.md) | [Part 2](./) | [2.2. Implement the task detail page](./2-2-Task-detail.md) |
