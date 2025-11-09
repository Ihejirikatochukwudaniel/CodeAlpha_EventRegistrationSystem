Event Registration System (Django)
# 🎫 Event Registration System API

```ascii
+-------------------+        +----------------------+
|       Event       |        |     Registration     |
+-------------------+        +----------------------+
| id                |        | id                   |
| title            |        | user (FK)            |
| description      | 1----*  | event (FK)          |
| location         |        | created_at           |
| start_time       |        | cancelled           |
| end_time         |        +----------------------+
| capacity         |
+-------------------+

```

A robust REST API for managing events and registrations, built with Django and Django REST Framework.

## ✨ Features

- 📅 Event management with capacity control
- 👥 User registration system
- 🔒 Token-based authentication
- 🎯 Registration status tracking
- ⚡ Real-time capacity checks
- 🔍 Event browsing for all users
- 🛡️ Protected registration endpoints
- 🎛️ Admin interface included

## 🚀 Quick Start

### Prerequisites

- Python 3.8+
- pip
- virtualenv

### Installation

1. Clone the repository and create a virtual environment:
```powershell
# Create and activate virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# Install dependencies
pip install -r requirements.txt
```

2. Apply database migrations:
```powershell
python manage.py migrate
```

3. Create a superuser (admin):
```powershell
python manage.py createsuperuser
```

4. Start the development server:
```powershell
python manage.py runserver
```

The API will be available at http://127.0.0.1:8000/api/

## 🔑 Authentication

The API uses token authentication. To get a token:

```http
POST /api/auth/token/
Content-Type: application/json

{
    "username": "your_username",
    "password": "your_password"
}
```

Response:
```json
{
    "token": "your-auth-token"
}
```

Use the token in subsequent requests:
```http
GET /api/registrations/
Authorization: Token your-auth-token
```

## 📚 API Endpoints

### Events

| Method | Endpoint | Auth Required | Description |
|--------|----------|---------------|-------------|
| GET | `/api/events/` | No | List all events |
| GET | `/api/events/{id}/` | No | Get event details |
| POST | `/api/events/{id}/register/` | Yes | Register for an event |

### Registrations

| Method | Endpoint | Auth Required | Description |
|--------|----------|---------------|-------------|
| GET | `/api/registrations/` | Yes | List my registrations |
| POST | `/api/registrations/{id}/cancel/` | Yes | Cancel a registration |

## 📋 Data Models

### Event
```python
{
    "id": 1,
    "title": "Sample Event",
    "description": "Event description",
    "location": "Event location",
    "start_time": "2025-11-10T10:00:00Z",
    "end_time": "2025-11-10T12:00:00Z",
    "capacity": 100,
    "spots_taken": 5
}
```

### Registration
```python
{
    "id": 1,
    "event": {
        "id": 1,
        "title": "Sample Event",
        ...
    },
    "created_at": "2025-11-09T01:00:00Z",
    "cancelled": false
}
```

## 💡 Usage Examples

### List Available Events
```http
GET /api/events/
```

### Register for an Event
```http
POST /api/events/1/register/
Authorization: Token your-auth-token
```

### View My Registrations
```http
GET /api/registrations/
Authorization: Token your-auth-token
```

### Cancel Registration
```http
POST /api/registrations/1/cancel/
Authorization: Token your-auth-token
```

## 🔧 Configuration

### Environment Variables
- `DEBUG`: Set to '0' in production (default: '1')
- `ALLOWED_HOSTS`: Comma-separated list of allowed hosts
- `DATABASE_URL`: Database connection URL (optional, defaults to SQLite)

### Database Support
- SQLite (default)
- PostgreSQL (set DATABASE_URL)

## 👨‍💻 Admin Interface

Access the admin interface at `/admin/` to:
- Manage events
- View registrations
- Handle user accounts
- Monitor system status

## 🔒 Security Features

1. Token Authentication
2. Permission-based access control
3. Capacity enforcement
4. Registration uniqueness checks
5. Proper error handling

## ⚠️ Error Responses

The API returns standard HTTP status codes:

- 200: Success
- 201: Created
- 400: Bad Request
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
- 500: Server Error

Error response format:
```json
{
    "detail": "Error message here"
}
```

## 🧪 Testing

Run the test suite:
```powershell
python manage.py test
```

The project includes tests for:
- API endpoints
- Authentication
- Registration logic
- Capacity limits
- Error cases

## 📝 Code Structure

```ascii
eventreg/
├── events/                 # Main app
│   ├── models.py          # Data models
│   ├── views.py           # API views
│   ├── serializers.py     # DRF serializers
│   ├── urls.py            # URL routing
│   ├── admin.py          # Admin interface
│   └── tests.py          # Test suite
├── eventreg/             # Project settings
│   ├── settings.py       # Configuration
│   ├── urls.py          # Main URL routing
│   └── wsgi.py          # WSGI config
├── manage.py            # Django CLI
├── requirements.txt     # Dependencies
└── README.md           # Documentation
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## 📜 License

This project is MIT licensed.
