# Repository overview

This repository is a small FastAPI and vanilla JavaScript web app for Mergington High School extracurricular activities. The application is intentionally simple: `src/app.py` contains the API and in-memory data, while `src/static/` contains the browser UI.

The GitHub Actions and `.github/steps/` content are exercise automation and lesson instructions, not part of the runtime application.

# Setup and running

Create the development environment with Python 3.13 and install dependencies:

```bash
pip install -r requirements.txt
```

Run the app from the repository root:

```bash
uvicorn src.app:app --reload --reload-include 'src/static/*'
```

The VS Code launch configuration `Launch Mergington WebApp` runs the same command. Port `8000` is forwarded by the dev container.

- Web UI: `http://localhost:8000/static/index.html`
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

The root route redirects to the static index page.

# Tests and linting

There is no test suite in the current tree and no configured lint command. `pytest.ini` sets `pythonpath = .`, so pytest imports resolve from the repository root.

The exercise documentation directs future test development to use pytest and add it to `requirements.txt`; tests should live under `tests/`.

Once tests exist, run all tests with:

```bash
pytest
```

Run one test module or a single test by node ID:

```bash
pytest tests/test_app.py
pytest tests/test_app.py::test_get_activities
```

For a test defined inside a class:

```bash
pytest tests/test_app.py::TestActivities::test_signup
```

Use FastAPI's `TestClient` for endpoint tests when following the exercise's pytest pattern.

# Architecture

- `src/app.py` creates the FastAPI application, mounts `src/static/` at `/static`, redirects `/` to the index page, and defines the API routes.
- `activities` is the only data store. It is a module-level dictionary keyed by activity name and is reset whenever the process restarts.
- Each activity contains `description`, `schedule`, `max_participants`, and `participants`.
- `/activities` is a read-only JSON representation of the complete in-memory dictionary.
- `POST /activities/{activity_name}/signup` validates the activity name and appends the query parameter `email` to that activity's participant list.
- `src/static/index.html` provides the page structure and form.
- `src/static/app.js` fetches `/activities` on load and submits signups to the POST endpoint. It URL-encodes activity names and email addresses.
- `src/static/styles.css` contains the full UI styling; there is no frontend framework or build step.

# Repository conventions

- Keep API routes in `src/app.py`; there is no router or service-layer structure.
- Activity names are used as dictionary keys and route path values. Preserve URL encoding when constructing activity URLs in JavaScript.
- Add static assets under `src/static/`; the FastAPI `/static` mount serves them directly.
- Treat `participants` as a list of student email strings and keep `max_participants` as an integer.
- Use the existing Mergington domain convention (`@mergington.edu`) in sample data and form placeholders.
- Preserve the existing vanilla DOM flow in `app.js`: fetch on `DOMContentLoaded`, update `activities-list`, and surface API success/error details in `messageDiv`.
- Keep exercise lesson changes and app implementation changes distinguishable: `.github/steps/` and `.github/workflows/` automate the exercise, while `src/` is the application.
