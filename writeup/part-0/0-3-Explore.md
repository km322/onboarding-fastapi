# 0.3. Explore the designs and code

## Explore the Figma designs

Before we look more closely at the code, let's check out the Figma designs for this todo app. As a developer, you'll need to know the basics of navigating Figma projects and translating designs into code. Follow the steps below to familiarize yourself with Figma, and feel free to explore further!

1. Open the [Onboarding Todo App Figma project](https://www.figma.com/file/8eRDNyOrYRgyN7NNb0mIXA/Onboarding-Todo-App).
2. If you're not signed in already, click "Log in" in the top right corner. Once you're signed in, you should see "View only" in the center of the top bar.
3. **Move the viewport:** Scroll or middle-click and drag to pan around. Pinch (trackpad) or scroll while holding `Ctrl` to zoom in and out.
4. **Select an element:** Click on an element in the main viewport or left sidebar to select it.
   1. Generally, Figma only lets you select an element if its parent (such as a frame or group) is currently selected, which can be unwieldy for deeply nested elements. To **select an element directly,** right-click on it in the viewport and choose "Select layer," then choose the element you want to select.
5. **Navigator panel:** The left sidebar has two sections: a page selector and a tree navigator.
   1. You should start out on the "Part 1" page, which contains all the designs we need for Part 1. Click on "Part 2" to view the Part 2 designs.
   2. In the tree navigator, you can click on an element to highlight it in the main viewport or click on the triangle next to it to show/hide its children.
6. **Properties and Export panels:** The right sidebar has three tabs at the top: Comment, Properties, and Export. We generally don't need to add comments as developers, so click on one of the other two tabs to see those panels.

   1. **Properties:** This panel shows style information from the currently selected element. If no element is selected, it shows a list of preset text and color styles which the designers have chosen.
      <details>
      <summary><strong>❓ Hint: Style values</strong></summary>

      _As of writing, in view-only mode this list doesn't actually tell you anything about the style values (color, font size, etc.), so to see those, you can either look at the properties of individual elements or ask your designers to write out all the values somewhere. For this todo app, all colors and font styles are defined already in the frontend starter code (see below), so you'll just need to match them to things in the Figma designs._
      </details>

   2. **Export:** This panel allows you to export any element as an image. We'll use this while developing the todo app, and it's likely that your future TSE projects will also have some custom icons or graphics which you'll want to export. Follow the steps below to export an element.
      1. Select the element.
      2. In the Export panel, click the + next to the element you want to export.
      3. Choose a file type (PNG, JPG, SVG, or PDF). SVG is the best in most cases because it can display at any size.
      4. Click Export.

## Explore the repository contents

Finally, let's examine the structure of the project and some important files. Here we stay specific to our stack, but you'll see similar patterns across projects inside and outside of TSE, even those that use other tech stacks. Most of the files also have comments explaining what each part of the code does in greater detail, and we encourage you to read through those as well.

As we've seen, the repo has two main folders: `backend` and `frontend`. Note that this is just one way to organize a full-stack project. Some projects place the frontend code inside the backend directory, structure the backend route handlers differently, place frontend style and test files in their own folders, etc. It doesn't really matter what convention you follow, as long as you stay consistent within each project.

In a deployed project, the frontend and backend are often hosted on their own servers. During development, we simulate this by placing them in separate directories and running each on a different port (3001 for the backend and 5173 for the frontend).

### Backend files

- [`pyproject.toml`](/backend/pyproject.toml) **marks this folder as a Python project** and tells [uv](https://docs.astral.sh/uv/) which Python version and packages the code needs. ([`pyproject.toml` guide](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/))
  <details>
  <summary><strong>Contents of pyproject.toml</strong></summary>

  - `requires-python`: The **Python version** that the code needs.
  - `dependencies`: Set of **packages that we use** in our own code and the allowed version numbers. uv refers to this when it installs dependencies (`uv sync`), and it automatically updates it when we add another package (`uv add <package>`). See the [uv dependencies docs](https://docs.astral.sh/uv/concepts/projects/dependencies/) for more info.
  - `[dependency-groups]`: Set of **packages that we use only during development** (such as Ruff, mypy, and pytest). If you run `uv add --dev <package>`, it adds the package here.
  - `[tool.*]`: **Settings for our tools.** For example, `[tool.ruff]` chooses which lint rules Ruff enforces, like the ESLint config from our [linting repo](https://github.com/TritonSE/linters) does for the frontend.
  </details>

- [`uv.lock`](/backend/uv.lock) **keeps track of the version of each dependency** which was last installed. This file is often quite large, and uv automatically updates it so there's generally no need to edit it manually. However, it's still very important to **include it in Git** because it ensures that different developers are using the same packages, thus avoiding conflicts.
- [`.python-version`](/backend/.python-version) **pins the Python version** (3.14). uv downloads it for you if you don't have it.
- `.venv` **contains Python and the code from all our dependencies.** `uv sync` creates it. This folder is often very large, and you generally won't need to look at anything inside it. Since `pyproject.toml` and `uv.lock` have all the information that uv needs, we have Git ignore the `.venv` folder.
- [`Makefile`](/backend/Makefile) defines the **scripts we can run** with `make <script-name>`.
  <details>
  <summary><strong>Contents of Makefile</strong></summary>

  - `start` starts the backend on port 3001 and restarts it whenever you save a backend file.
  - `test` runs our automated tests with pytest.
  - `lint-check` runs Ruff and mypy to scan our code for formatting problems, lint errors, and type errors. The pre-commit Git hook runs it before every commit.
  - `lint-fix` and `format` fix what they can automatically.
  </details>

- [`src/main.py`](/backend/src/main.py) is the **entry point** of our backend code. It creates the FastAPI `app`, sets up [CORS](https://fastapi.tiangolo.com/tutorial/cors/) so the frontend is allowed to call the backend, and includes the routes.
- [`src/config.py`](/backend/src/config.py) **reads our settings** from `backend/.env`.
- [`src/database.py`](/backend/src/database.py) **connects to MongoDB** when the backend starts and gives route functions access to the database through the `Database` parameter.
- [`src/exceptions.py`](/backend/src/exceptions.py) defines **errors shared by the whole backend,** such as `NotFound` (404).
- [`src/task`](/backend/src/task/) contains **everything about tasks.** We'll add a folder like this for each new type of data.
  - `router.py` contains the **route functions.** Each **route** is a specific path where the frontend can send an HTTP request to trigger the corresponding function.
  - `schemas.py` contains the **Pydantic schemas.** A **schema** defines the expected "shape" of an object, including its field names and their data types. FastAPI uses them to **validate** request bodies, sending a 422 error if the data have the wrong format.
  - `service.py` contains the **database queries,** written with PyMongo.
  - `exceptions.py` contains **errors specific to tasks,** such as `TaskNotFound`.
  - `__init__.py` is empty. It marks the folder as a Python package so we can import from it.
- [`tests`](/backend/tests/) contains the backend's **automated tests,** which `make test` runs.

<details>
<summary><strong>🤔 For new developers: How FastAPI runs this code</strong></summary>
<em>

Let's trace what happens when the frontend sends a `POST /api/task` request to create a task.

1. `make start` runs `fastapi dev src/main.py`, which starts the `app` from `main.py` on port 3001.
2. In `main.py`, `app.include_router(task_router)` tells FastAPI to handle every route in `task/router.py`.
3. In `task/router.py`, the router has `prefix="/api"`, so `@router.post("/task", ...)` above `create_task` handles `POST /api/task`. Similarly, `@router.get("/task/{task_id}")` above `get_task` handles `GET /api/task/{task_id}`, and FastAPI passes the ID to the function as `task_id`.
4. Before calling `create_task`, FastAPI checks the request body against `TaskCreate` in `task/schemas.py`. If the body is invalid, FastAPI sends a 422 error and never calls `create_task`.
5. `create_task` calls `service.create` in `task/service.py`, which adds `dateCreated` and inserts the task into MongoDB. MongoDB automatically gives each document its own [unique ID](https://www.mongodb.com/docs/manual/reference/bson-types/#std-label-objectid) in a field called `_id`.
6. FastAPI sends the returned `TaskResponse` back as JSON with a 201 status.

</em>
</details>

Example request flow: creating a new task

![](../images/create_task_backend_flow.png)

### Frontend files

- [`package.json`](/frontend/package.json) **denotes a Node package.** It lists the frontend's packages and its scripts, which we run with `npm run <script-name>`. `package-lock.json` and the `node_modules` folder work like the backend's `uv.lock` and `.venv`. ([`package.json` documentation](https://docs.npmjs.com/cli/v10/configuring-npm/package-json))
- [`index.html`](/frontend/index.html) contains the actual HTML document **where React injects all of its generated HTML** in the browser. Since we write all our pages and components in React, this is the only HTML file needed in the entire project. The file itself was generated by Vite, and we added some extra code to download the Rubik font from Google Fonts and tell the browser where the site favicon is located.
- [`src/main.tsx`](/frontend/src/main.tsx) is our **frontend's entry point.** It tells React where to inject our content in `index.html` and renders the `App` component from `src/App.tsx`.
- [`src/App.tsx`](/frontend/src/App.tsx) is the **root of our React application** code, where we set up `react-router` with our frontend pages. Note that the "routes" in this file are different from our backend API routes—here, we map each page to its own URL for the purpose of client-side routing. In general, the only other code in `App.tsx` should be things that we want to make available to all parts of the application.
- [`src/pages`](/frontend/src/pages/) stores the **pages of our frontend.** We currently have two pages: Home and About. The Home page displays a form for creating new tasks, while the About page contains some simple text (mainly to demonstrate how to link to another page).
  <details>
  <summary><strong>✅ Good practice: Unique page URLs</strong></summary>

  _Now that the industry has more advanced frontend technologies like React instead of raw HTML/CSS, the concept of a website "page" is a little more fluid than before. For instance, one React JavaScript file can dynamically render multiple different pages under the same URL. We still recommend mapping pages and URLs one-to-one for the purpose of keeping certain functionalities, like bookmarking pages._
  </details>

- [`src/components`](/frontend/src/components/) contains code for our **React components.** Each **component** is a reusable element of the frontend, such as a button, popup, or search bar. We write our components in [JSX](https://react.dev/learn/writing-markup-with-jsx), which is an extended, React-specific version of JavaScript/TypeScript that allows us to write HTML-like code directly in our JS/TS files.
  <details>
  <summary><strong>🤔 For new developers: Components and modularity</strong></summary>

  _The idea of components isn't unique to React, but it's definitely one of its defining characteristics. By writing different parts of our frontend into components, we make them more **modular**—easier to think about, reuse, and extend. Also, the "pages" of our application are technically React components too, but it's more helpful to separate them as a different type of abstraction._
  </details>

  <details>
  <summary><strong>Contents of src/components</strong></summary>

  - `Button` and `TextField` are the smallest and most reusable components. Because we'd expect these kinds of elements to be used in a lot of different ways, they are written generically, with lots of options. See the Figma file for illustrations of each component's variations.
  - `HeaderBar` is also a small component, but because we know it will only be used in one way (at the top of every page), we don't need to add any options.
  - `TaskForm` is the task creation form that you see on the Home page. It uses both `Button` and `TextField`. Note that this component contains both rendering logic (what gets displayed to the user) and some business logic (performing some operations when the user clicks Save). This is common in medium-to-large components—as the size of the component increases, so does the amount of logic it encapsulates.
  - The **CSS files** (ending in `.css`) in this folder provide styles to our components, including colors, fonts, borders, positioning, etc. We actually use CSS Modules (hence the `.module.css`; automatically enabled with CRA) so that the styles in each file only get applied to components that specifically import those styles.
  - The **test files** (ending in `.test.tsx`) in this folder define automated unit tests for each component, which are helpful for preventing regressions (unintentionally breaking things when we make changes). We use [Vitest](https://vitest.dev/guide/) and [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) to run these tests. There is only one test file in the starter code, `TaskForm.test.tsx`, because that's the only component with enough complexity to merit testing. In TSE, we generally encourage automated testing of medium-complexity components and helper functions, including on the backend if worthwhile.
  </details>

- [`src/api`](/frontend/src/api/) contains our **frontend API client**—a set of helper functions that send HTTP requests to our backend routes, which we discussed above, and parse the responses. No frontend page or component should send any HTTP requests directly; instead, they should call these functions. We recommend gathering all the API request code in one place like this to make it easier to understand and maintain.
- [`src/globals.css`](/frontend/src/globals.css) contains the application's **global styles.** This includes things like app colors and fonts, common text styles, and other styles that we want to apply to everything in the application. We can also override these styles with more specific CSS Modules stylesheets.

With that massive exposition dump over, take a deep breath. You made it, now let's start coding!

| Previous                                         | Up           | Next                                         |
| ------------------------------------------------ | ------------ | -------------------------------------------- |
| [0.2. Clone and run the project](./0-2-Clone.md) | [Part 0](./) | [Part 1. Minimum viable product](../part-1/) |
