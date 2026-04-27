# My Moringa Project

A lightweight FastAPI web application with built-in testing and health check endpoints.

## Overview

This is a **FastAPI-based project** designed as a foundational web service template. It includes two simple HTTP endpoints, automated testing with pytest, and production-ready dependencies configured for deployment.

**Repository**: [Socialstranger/my-moringa-project](https://github.com/Socialstranger/my-moringa-project)  
**Language**: Python 100%  
**Status**: Active (Last updated: April 27, 2026)

## Features

- ✅ **FastAPI Framework**: Modern, fast Python web framework with automatic API documentation
- ✅ **Health Check Endpoint**: Monitor service availability with `/health`
- ✅ **Root Endpoint**: Basic greeting service at `/`
- ✅ **Automated Testing**: Comprehensive test suite with pytest and TestClient
- ✅ **Production Server**: Uvicorn ASGI server with standard extensions

## Project Structure

```
my-moringa-project/
├── app/
│   ├── __init__.py          # Package initialization
│   └── main.py              # FastAPI application and endpoints
├── tests/
│   ├── __init__.py          # Test package initialization
│   └── test_main.py         # Unit tests for app endpoints
├── requirements.txt         # Python dependencies
└── .gitignore              # Git ignore configuration
```

## Endpoints

### GET `/`
**Description**: Root endpoint that returns a greeting message.

**Response**:
```json
{
  "message": "Hello World"
}
```

### GET `/health`
**Description**: Health check endpoint for service monitoring.

**Response**:
```json
{
  "status": "ok"
}
```

## Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Socialstranger/my-moringa-project.git
   cd my-moringa-project
   ```

2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

### Running the Application

Start the development server:
```bash
uvicorn app.main:app --reload
```

The application will be available at `http://localhost:8000`

**Interactive API Documentation**: Visit `http://localhost:8000/docs` for Swagger UI

### Running Tests

Execute the test suite:
```bash
pytest
```

Run tests with verbose output:
```bash
pytest -v
```

Run tests with coverage:
```bash
pytest --cov=app tests/
```

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| **fastapi** | 0.103.2 | Web framework for building APIs |
| **uvicorn[standard]** | 0.23.2 | ASGI server for production deployment |
| **pytest** | 7.4.2 | Testing framework |
| **httpx** | 0.25.0 | HTTP client for async requests |

See `requirements.txt` for complete dependency list.

## Git Configuration

The repository is configured with:
- **Python-specific ignores**: `__pycache__/`, `*.py[cod]`, `*$py.class`
- **Test cache**: `.pytest_cache/` directory ignored

## Development Workflow

This project follows standard FastAPI development practices:

1. **Feature branch**: Created from `feature/fastapi-setup-*` branch naming convention
2. **Testing**: All endpoints have corresponding unit tests in `tests/`
3. **Code structure**: Clear separation between application logic (`app/`) and tests (`tests/`)

## API Testing Example

```bash
# Test root endpoint
curl http://localhost:8000/

# Test health endpoint
curl http://localhost:8000/health

# Using Python requests
python -c "
import httpx
client = httpx.Client()
response = client.get('http://localhost:8000/')
print(response.json())
"
```

## Next Steps

- Add route handlers for specific business logic
- Implement database integration (SQLAlchemy, tortoise-orm, etc.)
- Configure environment variables with `.env`
- Add request/response validation models using Pydantic
- Expand test coverage with integration tests
- Set up CI/CD pipeline (GitHub Actions)
- Deploy to cloud platform (Heroku, AWS, GCP, etc.)

## License

No license specified. See repository settings for details.

## Author

[Socialstranger](https://github.com/Socialstranger)

---

**Last Updated**: April 27, 2026