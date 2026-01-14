# Task Manager REST API

Simple backend REST API built using Django and Django REST Framework.
Supports CRUD operations for managing tasks with SQLite database.

## Features
- Create tasks
- List tasks
- View task details
- Update tasks
- Delete tasks
- Status (pending/completed)
- Timestamps

## Tech Stack
- Python
- Django
- Django REST Framework
- SQLite
- JSON
- REST/HTTP

## Run Instructions

1. Clone the repository
   git clone <your-repo-link>

2. Navigate to project folder
   cd TaskManager

3. Install dependencies
   pip install -r requirements.txt

4. Apply migrations
   python manage.py migrate

5. Run server
   python manage.py runserver

6. Open in browser
   http://127.0.0.1:8000/api/tasks/

## Example JSON (POST)
{
  "title": "Buy Milk",
  "description": "Store se",
  "status": "pending"
}

## Future Enhancements
- Authentication
- Pagination
- Deployment
- PostgreSQL
- Docker
