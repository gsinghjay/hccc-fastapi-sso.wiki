Okay, let's break down how authentication works in our FastAPI SSO application.

**1. Login Flow and JWT Token Generation**

*   **Endpoint:** User login is handled by the `/api/v1/auth/login` endpoint (defined in `app/api/v1/auth.py`). This is a `POST` endpoint that expects a `LoginRequest` in the request body.
*   **Credentials:** The `LoginRequest` schema (`app/schemas/auth.py`) defines that users need to provide their `email` and `password` to log in.
*   **Authentication Service:**  The `/login` endpoint handler calls the `AuthService.authenticate_user` function (`app/services/auth.py`).
*   **User Retrieval and Password Verification:** Inside `authenticate_user`:
    *   It uses `UserRepository` (SQLAlchemyUserRepository in `app/repositories/user.py`) to fetch the user from the database based on the provided `email`.
    *   If the user is not found, a `UserNotFoundError` is raised.
    *   If the user is found, `verify_password` function (`app/core/hashing.py`) compares the provided `password` with the `hashed_password` stored in the database.
    *   If the password verification fails, an `AuthenticationError` is raised.
*   **JWT Token Creation:** Upon successful authentication (user found and password verified), the `create_access_token` function (`app/core/security.py`) is called.
    *   This function generates a JWT token.
    *   The token's payload includes:
        *   `sub` (subject): User's email.
        *   `exp` (expiration):  Token expiration time, configured by `ACCESS_TOKEN_EXPIRE_MINUTES` setting (default 8 days).
    *   The token is signed using the `SECRET_KEY` and `JWT_ALGORITHM` from the application settings.
*   **Token Response:** The `authenticate_user` function returns the generated JWT token. The `/login` endpoint handler then wraps this token in a `TokenResponse` schema (`app/schemas/auth.py`), which includes the `access_token` and `token_type` (always "bearer"). This `TokenResponse` is sent back to the client in the response body.

```mermaid
sequenceDiagram
    participant Client
    participant FastAPI API
    participant AuthService
    participant UserRepository
    participant Database

    Client->>FastAPI API: POST /api/v1/auth/login, {email, password}
    FastAPI API->>AuthService: authenticate_user(email, password)
    AuthService->>UserRepository: get_by_email(email)
    UserRepository->>Database: SELECT User WHERE email = email
    Database-->>UserRepository: User Data or None
    UserRepository-->>AuthService: User or None
    alt User found and password valid
        AuthService->>AuthService: Verify Password
        AuthService->>AuthService: Generate JWT Token
        AuthService-->>FastAPI API: JWT Token
        FastAPI API-->>Client: 200 OK, {access_token, token_type}
    else User not found or invalid password
        AuthService-->>FastAPI API: AuthenticationError
        FastAPI API-->>Client: 401 Unauthorized, {detail: "Invalid credentials"}
    end
```

**2. Token Verification Process**

* **Protected Endpoints and Authentication Dependencies:** Endpoints that require authentication are protected using two main dependency functions from `app/dependencies/auth.py`:
  * `get_current_user`: For routes that require authentication
  * `get_current_user_optional`: For routes that can work with both authenticated and unauthenticated users

* **OAuth2 Scheme:** Both dependencies use `OAuth2PasswordBearer` configured to look for Bearer tokens in the Authorization header, with the token URL set to `{API_V1_PATH}/auth/login`.

* **Token Validation Process:**
  * The dependencies extract the JWT token from the Authorization header
  * They decode and verify the token using the configured `SECRET_KEY` and `JWT_ALGORITHM`
  * For expired tokens, they raise an `HTTPException` with "Token has expired" message
  * For invalid tokens, they raise an `HTTPException` with "Could not validate credentials" message
  * For valid tokens, they query the database to retrieve the corresponding user
  * If the user is not found, they raise an `HTTPException` with "User not found" message

* **Usage in Routes:**
```python
@router.get("/me")
async def get_current_user_info(
    current_user: Annotated[User, Depends(get_current_user)]
):
    return current_user

@router.get("/profile")
async def get_profile(
    current_user: Annotated[User | None, Depends(get_current_user_optional)]
):
    if current_user:
        return {"profile": current_user}
    return {"profile": "anonymous"}
```

```mermaid
sequenceDiagram
    participant Client
    participant FastAPI API
    participant AuthDependency
    participant Database
    participant ErrorHandler

    Client->>FastAPI API: GET /api/v1/users/me, Authorization: Bearer <token>
    FastAPI API->>AuthDependency: get_current_user(token)
    AuthDependency->>AuthDependency: Decode JWT Token
    
    alt Token Invalid
        AuthDependency-->>ErrorHandler: HTTPException (401)<br/>"Could not validate credentials"
        ErrorHandler-->>Client: 401 Unauthorized
    else Token Expired
        AuthDependency-->>ErrorHandler: HTTPException (401)<br/>"Token has expired"
        ErrorHandler-->>Client: 401 Unauthorized
    else Token Valid
        AuthDependency->>Database: Query User by Email
        
        alt User Found
            Database-->>AuthDependency: User
            AuthDependency-->>FastAPI API: User
            FastAPI API-->>Client: 200 OK, UserResponse
        else User Not Found
            Database-->>AuthDependency: None
            AuthDependency-->>ErrorHandler: HTTPException (401)<br/>"User not found"
            ErrorHandler-->>Client: 401 Unauthorized
        end
    end
```

**3. Protected Endpoint Access**

*   **Dependency Injection:** Protected endpoints use FastAPI's dependency injection system with our authentication dependencies:
    * Required Authentication: `Depends(get_current_user)`
    * Optional Authentication: `Depends(get_current_user_optional)`
*   **Authentication Flow:**
    * When a request hits a protected endpoint, FastAPI's dependency injection system ensures the authentication dependency is executed before the endpoint handler
    * The dependency validates the JWT token and retrieves the user from the database
    * If authentication fails, an appropriate HTTP error response is returned
    * If authentication succeeds, the endpoint handler receives the authenticated User object

```mermaid
sequenceDiagram
    participant Client
    participant FastAPI API
    participant Middleware
    participant AuthDependency
    participant UserRepository
    participant Database

    Client->>FastAPI API: GET /api/v1/users/me, Authorization: Bearer <token>
    FastAPI API->>Middleware: (Incoming Request)
    Middleware->>FastAPI API: Next Handler
    FastAPI API->>AuthDependency: get_current_user (Dependency)
    AuthDependency->>AuthDependency: Validate JWT Token
    AuthDependency->>UserRepository: get_by_email(email from token)
    UserRepository->>Database: SELECT User WHERE email = email
    Database-->>UserRepository: User Data or None
    UserRepository-->>AuthDependency: User or None
    alt User found
        AuthDependency-->>FastAPI API: User
        FastAPI API->>FastAPI API: Endpoint Logic
        FastAPI API-->>Client: 200 OK, UserResponse
    else User not found or token invalid
        AuthDependency-->>FastAPI API: HTTPException (401/404)
        FastAPI API-->>Middleware: (Exception Handling)
        Middleware-->>Client: 401/404 Error Response
    end
```

// ... rest of the file remains unchanged ...