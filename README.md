# Daily Budget App

A Django-based budget tracking application with a Flutter frontend.

## Overview

This project consists of two main components:
1. A Django backend that provides REST API endpoints for budget data
2. A Flutter frontend that consumes the API and provides a modern user interface

## Prerequisites

- Python 3.x
- Flutter SDK (https://flutter.dev)
- Git

## Installation

### Backend Setup

1. Navigate to the dailyBudget directory:
   ```bash
   cd /workspace/project/dailyBudget
   ```

2. Install dependencies (if any):
   ```bash
   pip install django
   ```

3. Run database migrations:
   ```bash
   python manage.py migrate
   ```

4. Create a superuser (optional):
   ```bash
   python manage.py createsuperuser
   ```

5. Start the development server:
   ```bash
   python manage.py runserver 8000
   ```

### Frontend Setup

1. Navigate to the flutter_app directory:
   ```bash
   cd /workspace/project/flutter_app
   ```

2. Install dependencies:
   ```bash
   flutter pub get
   ```

3. Run the app:
   ```bash
   flutter run
   ```

## API Endpoints

- `GET /api/budget/`: Get budget data for the current user

## Development

### Backend Development

The Django backend is located in the dailyBudget directory. You can modify the views, models, and other components as needed.

### Frontend Development

The Flutter frontend is located in the flutter_app directory. You can modify the UI and add new features using Flutter's widget system.

## Deployment

For production deployment, you'll need to:
1. Set up a proper web server (e.g., Nginx) for serving static files
2. Configure Django to run with Gunicorn or uWSGI
3. Deploy the Flutter app as a standalone application
4. Secure your API endpoints with authentication and rate limiting

## Contributing

Contributions are welcome! Please fork the repository, make your changes, and submit a pull request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.