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
        *   `sub` (subject): User's ID (`user.id`).
        *   `email`: User's email.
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

*   **Protected Endpoints and `verify_token` Dependency:** Endpoints that require authentication are protected using the `Security(security)` dependency in FastAPI (see `app/api/v1/auth.py` and `app/api/v1/users.py`).  Specifically, they use `oauth2_scheme` which is an `OAuth2PasswordBearer` configured to look for a Bearer token in the Authorization header.
*   **`verify_token` Function:** The `verify_token` function (`app/core/security.py`) is used as a dependency. When a protected endpoint is accessed, FastAPI automatically calls this dependency.
*   **Token Extraction:** `verify_token` extracts the JWT token from the `Authorization` header (using `oauth2_scheme`).
*   **Decoding and Validation:** It then calls the `decode_token` function (`app/core/security.py`) to:
    *   Decode the JWT token.
    *   Verify the token's signature using the `SECRET_KEY` and `JWT_ALGORITHM`.
    *   Check if the token is expired (`exp` claim).
*   **Token Data and Error Handling:**
    *   If the token is valid, `decode_token` returns the decoded payload (claims). `verify_token` then validates that the payload contains `sub`, `email`, and `exp` claims and returns a `TokenData` object (`app/schemas/auth.py`) with this information.
    *   If the token is invalid (signature verification fails, token expired, missing claims, etc.), `decode_token` or `verify_token` raises an `HTTPException` with a `401 Unauthorized` status code. This prevents access to the protected endpoint.

```mermaid
sequenceDiagram
    participant Client
    participant FastAPI API
    participant Security Utilities

    Client->>FastAPI API: POST /api/v1/auth/verify, Authorization: Bearer <token>
    FastAPI API->>Security Utilities: verify_token(token)
    Security Utilities->>Security Utilities: Decode and Validate JWT Token
    alt Token is valid
        Security Utilities-->>FastAPI API: TokenData {sub, email, exp}
        FastAPI API-->>Client: 200 OK, TokenData
    else Token is invalid or expired
        Security Utilities-->>FastAPI API: JWTError
        FastAPI API-->>Client: 401 Unauthorized, {detail: "Could not validate credentials"}
    end
```

**3. Protected Endpoint Access**

*   **Dependency Injection:** To protect an endpoint, you include `Security(security)` as a dependency in the endpoint function definition (e.g., in `app/api/v1/users.py` for `/users/me` and `/users/me` endpoints).  This `security` object is the `HTTPBearer` scheme defined in `app/api/v1/auth.py`.
*   **Authentication Gatekeeper:** When a request hits a protected endpoint like `/users/me`, FastAPI's dependency injection system ensures that the `Security(security)` dependency (which triggers `verify_token`) is executed *before* the endpoint function (`get_current_user_profile`).
*   **User Retrieval (`get_current_user`):**  For endpoints needing the actual `UserResponse` object, the `get_current_user` dependency (`app/core/security.py`) is used. It depends on `verify_token`.
    *   `get_current_user` first calls `verify_token` to validate the token and get `TokenData`.
    *   Then, it uses `UserService` to fetch the user from the database using the `sub` (user ID) extracted from the `TokenData`.
    *   It returns a `UserResponse` object for the authenticated user, making the user profile accessible to the endpoint handler.
*   **Access Control:** If `verify_token` or `get_current_user` raises an `HTTPException`, FastAPI automatically returns a `401 Unauthorized` response, and the endpoint function is *not* executed. Only requests with valid JWT tokens will successfully pass through these dependencies and reach the protected endpoint logic.

```mermaid
sequenceDiagram
    participant Client
    participant FastAPI API
    participant Middleware
    participant Security Utilities
    participant UserRepository
    participant Database

    Client->>FastAPI API: GET /api/v1/users/me, Authorization: Bearer <token>
    FastAPI API->>Middleware: (Incoming Request)
    Middleware->>FastAPI API: Next Handler
    FastAPI API->>Security Utilities: get_current_user (Dependency)
    Security Utilities->>Security Utilities: verify_token(token)
    Security Utilities->>UserRepository: get_by_id(user_id from token)
    UserRepository->>Database: SELECT User WHERE id = user_id
    Database-->>UserRepository: User Data or None
    UserRepository-->>Security Utilities: User or None
    alt User found
        Security Utilities-->>FastAPI API: UserResponse
        FastAPI API->>FastAPI API: Endpoint Logic
        FastAPI API-->>Client: 200 OK, UserResponse
    else User not found or token invalid
        Security Utilities-->>FastAPI API: HTTPException (401/404)
        FastAPI API-->>Middleware: (Exception Handling)
        Middleware-->>Client: 401/404 Error Response
    end
```

**4. Security Features Implemented**

*   **JWT (JSON Web Tokens):**  Industry-standard for secure token-based authentication.
*   **HTTPS:** Enforced in production via middleware and Traefik configuration (redirects HTTP to HTTPS).
*   **Secure Password Hashing:** Passwords are hashed using bcrypt (`app/core/hashing.py`), a strong and widely-recommended hashing algorithm.
*   **Secret Key Management:**  `SECRET_KEY` for JWT signing is managed via environment variables and handled as a `SecretStr` for security, preventing accidental exposure in logs.
*   **Token Expiration:** JWT tokens have a limited lifespan (default 8 days) to reduce the window of opportunity for token misuse if compromised.
*   **Input Validation:** Pydantic schemas are used to validate login requests (`LoginRequest`) and other inputs, preventing common vulnerabilities like injection attacks.
*   **Error Handling:**  Authentication failures return `401 Unauthorized` status codes with `WWW-Authenticate: Bearer` headers, following best practices.

**5. Security Middleware and Headers**

*   **Security Headers Middleware:**  `SecurityHeadersMiddleware` (`app/core/middleware.py`) adds various security headers to responses:
    *   `X-Content-Type-Options: nosniff`
    *   `X-XSS-Protection: 1; mode=block`
    *   `Referrer-Policy: strict-origin-when-cross-origin`
    *   `X-Frame-Options: DENY` (Production) / `SAMEORIGIN` (Development)
    *   `X-Permitted-Cross-Domain-Policies: none`
    *   `Cross-Origin-Opener-Policy: same-origin`
    *   `Cross-Origin-Resource-Policy: same-origin`
    *   `Cross-Origin-Embedder-Policy: require-corp`
    *   `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload` (Production) / `max-age=31536000; includeSubDomains` (Development)
    *   `Content-Security-Policy`:  Strict CSP in production, more permissive in development for tools like ReDoc.
    *   `Permissions-Policy`: Restrict browser features.
*   **CORS (Cross-Origin Resource Sharing):**  Configured via middleware (`CORSMiddleware`) to control which origins can access the API, preventing unauthorized cross-domain requests. CORS origins are configurable via environment variables.

```mermaid
sequenceDiagram
    participant Client
    participant Traefik
    participant SecurityHeadersMiddleware
    participant CORSMiddleware
    participant RateLimitMiddleware
    participant FastAPI API
    participant Database

    Client->>Traefik: HTTPS Request
    Traefik->>Traefik: SSL Termination
    Traefik->>SecurityHeadersMiddleware: Forward Request
    
    SecurityHeadersMiddleware->>SecurityHeadersMiddleware: Add Security Headers
    note over SecurityHeadersMiddleware: X-Content-Type-Options<br/>X-XSS-Protection<br/>Referrer-Policy<br/>X-Frame-Options<br/>etc.
    
    SecurityHeadersMiddleware->>CORSMiddleware: Forward Request
    CORSMiddleware->>CORSMiddleware: CORS Validation
    alt Invalid CORS
        CORSMiddleware-->>Client: 403 Forbidden
    end
    
    CORSMiddleware->>RateLimitMiddleware: Forward Request
    RateLimitMiddleware->>RateLimitMiddleware: Check Rate Limits
    alt Rate Limit Exceeded
        RateLimitMiddleware-->>Client: 429 Too Many Requests
    end
    
    RateLimitMiddleware->>FastAPI API: Forward Request
    FastAPI API->>Database: Process Request
    Database-->>FastAPI API: Response
    FastAPI API-->>Client: Response with Security Headers
```

**6. Rate Limiting**

The application implements rate limiting to protect against abuse and ensure fair usage of the API:

```mermaid
sequenceDiagram
    participant Client
    participant RateLimitMiddleware
    participant Redis
    participant FastAPI API

    Client->>RateLimitMiddleware: Request
    RateLimitMiddleware->>Redis: Get Request Count for IP/Token
    Redis-->>RateLimitMiddleware: Current Count
    
    alt First Request in Window
        RateLimitMiddleware->>Redis: Set Counter = 1, Set TTL
    else Existing Counter
        RateLimitMiddleware->>Redis: Increment Counter
    end
    
    alt Counter <= Limit
        RateLimitMiddleware->>FastAPI API: Forward Request
        FastAPI API-->>RateLimitMiddleware: Response
        RateLimitMiddleware-->>Client: Response with Rate Limit Headers
        note over Client,RateLimitMiddleware: X-RateLimit-Limit<br/>X-RateLimit-Remaining<br/>X-RateLimit-Reset
    else Counter > Limit
        RateLimitMiddleware-->>Client: 429 Too Many Requests
        note over Client,RateLimitMiddleware: Retry-After Header
    end
```

**7. Error Handling**

The application implements comprehensive error handling across all layers:

```mermaid
sequenceDiagram
    participant Client
    participant FastAPI API
    participant ErrorHandler
    participant AuthService
    participant Database

    Client->>FastAPI API: Request
    
    alt Authentication Error
        FastAPI API->>AuthService: Authenticate
        AuthService-->>FastAPI API: AuthenticationError
        FastAPI API->>ErrorHandler: Handle AuthenticationError
        ErrorHandler-->>Client: 401 Unauthorized<br/>{detail: "Invalid credentials"}
    else User Not Found
        FastAPI API->>Database: Query User
        Database-->>FastAPI API: UserNotFoundError
        FastAPI API->>ErrorHandler: Handle UserNotFoundError
        ErrorHandler-->>Client: 404 Not Found<br/>{detail: "User not found"}
    else Validation Error
        FastAPI API->>FastAPI API: Validate Request
        FastAPI API->>ErrorHandler: Handle ValidationError
        ErrorHandler-->>Client: 422 Unprocessable Entity<br/>{detail: [validation errors]}
    else Database Error
        FastAPI API->>Database: Query
        Database-->>FastAPI API: DatabaseError
        FastAPI API->>ErrorHandler: Handle DatabaseError
        ErrorHandler-->>Client: 500 Internal Server Error<br/>{detail: "Database error"}
    else Rate Limit Error
        FastAPI API->>ErrorHandler: Handle RateLimitExceeded
        ErrorHandler-->>Client: 429 Too Many Requests<br/>{detail: "Rate limit exceeded"}
    end
```

This comprehensive authentication setup ensures that our FastAPI SSO application is secure and follows industry best practices for user authentication and authorization.