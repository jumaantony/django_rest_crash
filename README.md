# Django REST Crash

A Django project with Django REST Framework, using Poetry for dependency management and the src layout for a clean package structure.

## Requirements

- Python 3.13+
- Poetry

## Setup

```bash
poetry install
```

## Running the Project

```bash
poetry run python manage.py runserver
```

Or activate the virtual environment first:

```bash
poetry shell
python manage.py runserver
```

## Project Structure

```
django-rest-crash/
├── manage.py                 # Django CLI entry point (run from project root)
├── pyproject.toml            # Poetry config & dependencies
├── poetry.lock               # Locked dependency versions
├── README.md
└── src/
    └── django_rest_crash/    # Main Django project package
        ├── __init__.py
        ├── settings.py       # Django settings
        ├── urls.py           # Root URL configuration
        ├── wsgi.py           # WSGI application entry point
        ├── asgi.py           # ASGI application entry point
        └── apps/             # Django apps live here
            └── __init__.py
```

### Why This Structure?

- **src layout**: The `src/` directory keeps the installable package separate from project root files. Poetry expects `django_rest_crash` under `src/` (see `pyproject.toml`).

- **manage.py at root**: Placed at the project root so you can run `python manage.py` without changing directories. It adds `src/` to `sys.path` so the `django_rest_crash` package is importable.

- **apps/ subfolder**: A dedicated place for your Django apps (e.g. `apps/todos/`, `apps/users/`). Create new apps with:
  ```bash
  poetry run python manage.py startapp myapp src/django_rest_crash/apps/myapp
  ```

## Dependencies

- **Django** (via djangorestframework)
- **Django REST Framework** – API building
- **django-filter** – Filtering for DRF
- **markdown** – Markdown support for DRF browsable API
