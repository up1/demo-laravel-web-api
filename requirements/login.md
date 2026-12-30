# Login feature


## User flow
1. User navigates to the login web page
   - GET /login
2. User enters their credentials (username and password)
3. User clicks the "Login" button
4. User submits the login form to web application
   - POST /login
4. Call the API to validate the credentials (POST /api/login)
   -  Check username and password against the database
   -  Password must encrypt with bcrypt before checking against the database
   - Store login activity into database
      - Record user ID, login status[success|failure], login timestamp, and Client's IP address
   -  If credentials are valid, return success response
      - JWT token in response body (e.g., {"token": "<jwt_token>"})
      - token expiration time in response body (e.g., {"expires_in": 3600})
   -  If credentials are invalid, return error response
      - Error message in response body (e.g., {"error": "Invalid credentials"})
5. Web application handles the API response
   -  If success, store the JWT token and expiration time in the client in secure cookies
   -  If error, display the error message to the user
6. User is redirected based on the login result
   -  If login is successful, redirect to the dashboard page
   -  If login fails, stay on the login page and display the error message

## Input validation

- Username must be a valid email address
- Password must meet the following criteria:
  - Minimum length of 8 characters
  - At least one uppercase letter
  - At least one lowercase letter
  - At least one digit
  - At least one special character (e.g., !@#$%^&*)

- All input fields must be properly sanitized to prevent SQL injection and XSS attacks
- All input fields must be validated on both client-side and server-side to ensure data integrity and security

## API specification

### POST /api/login
- Request body:
  - username: string (valid email address)
  - password: string (must meet the password criteria)
- Response:
  - Success (HTTP 200):
    - token: string (JWT token)
    - expires_in: integer (token expiration time in seconds)
  - Error (HTTP 401):
    - error: string (error message, e.g., "Invalid credentials")
  - Error (HTTP 400):
    - error: string (error message, e.g., "Invalid input")
  - Error (HTTP 500):
    - error: string (error message, e.g., "Internal server error")

## Database schema

### Users table
- id: integer (primary key, auto-increment)
- username: string (unique, valid email address)
- password: string (hashed with bcrypt)
- first_name: string
- last_name: string
- created_at: timestamp (default current timestamp)
- updated_at: timestamp (default current timestamp on update)

### Login activity table
- id: integer (primary key, auto-increment)
- user_id: integer (foreign key to users table)
- status: enum('success', 'failure')
- ip_address: string (client's IP address)
- created_at: timestamp (default current timestamp)