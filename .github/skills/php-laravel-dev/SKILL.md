---
name: php-laravel-dev

description: Develop web and REST API applications using PHP and Laravel with MySQL for database management
---

## Inputs
1. User's requirement

## Workflow of Web Development with PHP and Laravel
1. Analyze user requirements and define the scope of the web application.
   1.1 User requirements gathering and analysis.
   1.2 Analyze UI from Mockup HTML/CSS design.
2. Set up the development environment.
   2.1 Install PHP, Composer, and necessary dependencies.
   2.2 Set up Laravel framework.
   2.3 Configure MySQL database connection in Laravel.
3. Implement the web application functionality.
   3.1 Define routes and controllers in Laravel.
   3.2 Create Blade templates for rendering views.
       - https://laravel.com/php/docs/blade
   3.3 Implement database operations using Eloquent ORM.
       - https://laravel.com/php/docs/13.x/eloquent
4. Test the web application with Laravel's testing tools.
   4.1 Write test scripts for UI interactions and application functionality.
   4.2 Execute tests and verify expected behavior.
   4.3 Debug and fix any issues identified during testing.
   4.4 Repeat testing until all issues are resolved and the application behaves as expected.

## Project Structure
```
api/
  Dockerfile
web/
  Dockerfile
docker-compose.yml
```

## Technologies
- PHP
- Laravel for web framework
- Bootstrap 5.3 for UI styling
- MySQL for database management
- Docker compose for containerized development environment

## Command line to run the application

```bash
# Build and run for web application
docker compose up --build -d web

# Build and run for API application
docker compose up --build -d api

# Access web
# Open http://localhost:8080 in your browser

# Access API
# Open http://localhost:8081 in your browser
```

## Best Practices for PHP and Laravel
- Follow PSR standards for coding style and structure.
- Use Laravel's built-in features for routing, controllers, and models.
- Keep views clean and use Blade templating efficiently.
- Validate and sanitize user inputs to prevent security vulnerabilities.
- Use Eloquent ORM for database interactions and avoid raw queries when possible.
- Write unit and feature tests to ensure application stability.
- Keep dependencies up-to-date and manage them properly using Composer.
- Optimize performance by caching and minimizing database queries.
- Maintain a consistent project structure for better maintainability.
- Document code and project structure for easier onboarding of new developers.