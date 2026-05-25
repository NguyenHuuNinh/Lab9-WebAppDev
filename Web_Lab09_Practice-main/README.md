# LAB 09 PRACTICE REPORT - Secure Customer API with JWT Authentication

## Student Information
- **Name:** Võ Trí Khôi
- **Student ID:** ITCSIU24045
- **Class:** Group 2

## Features Implemented

### Authentication
- ✅ User registration
- ✅ User login with JWT
- ✅ Logout
- ✅ Get current user
- ✅ Password hashing with BCrypt

### Authorization
- ✅ Role-based access control (USER, ADMIN)
- ✅ Protected endpoints
- ✅ Method-level security with @PreAuthorize

## API Endpoints

### Public Endpoints
- POST /api/auth/register
- POST /api/auth/login

### Protected Endpoints (Authenticated)
- GET /api/auth/me
- POST /api/auth/logout
- GET /api/customers
- GET /api/customers/{id}

### Admin Only Endpoints
- POST /api/customers
- PUT /api/customers/{id}
- DELETE /api/customers/{id}
- GET /api/admin/users
- PUT /api/admin/users/{id}/role

## Test Users
| Username | Password | Role |
|----------|----------|------|
| admin | password123 | ADMIN |
| john | password123 | USER |
| jane | password123 | USER |

## How to Run
1. Create database: `customer_management`
2. Run SQL scripts to create tables
3. Update `application.properties` with your MySQL credentials
4. Run: `mvn spring-boot:run`
5. Test with Thunder Client using provided collection

## Testing
Import Postman collection: `Secure_Customer_API.postman_collection.json`

All endpoints tested and working.

## Security
- Passwords hashed with BCrypt
- JWT tokens with 24-hour expiration
- Stateless authentication
- CORS enabled for frontend
- Protected endpoints with Spring Security

## Known Issues
- [List any bugs]

## Time Spent
Approximately [X] hours

## Project Structure
```
secure-customer-api.zip
├── src/main/java/com/example/securecustomerapi/
│   ├── entity/
│   │   ├── User.java
│   │   └── Role.java
│   ├── dto/ (all DTOs)
│   ├── repository/
│   │   └── UserRepository.java
│   ├── security/
│   │   ├── JwtTokenProvider.java
│   │   ├── JwtAuthenticationFilter.java
│   │   ├── JwtAuthenticationEntryPoint.java
│   │   └── SecurityConfig.java
│   ├── service/
│   │   ├── CustomUserDetailsService.java
│   │   ├── UserService.java
│   │   └── UserServiceImpl.java
│   └── controller/
│       ├── AuthController.java
│       └── CustomerRestController.java (updated)
├── pom.xml
└── README.md
```

## Application Code Flow

### 1. Registration Flow
This flow handles new user registration in the system.

1. **HTTP Request**: Client sends `POST http://localhost:8080/api/auth/register` with user details in JSON body.
2. **Controller**: `AuthController.register()` receives and validates the `RegisterRequestDTO`.
3. **Service Layer**: Controller calls `UserService.register(registerRequest)`.
4. **Validation**: Service checks if username/email already exists using `UserRepository.existsByUsername()` and `existsByEmail()`.
5. **Password Hashing**: Password is encoded using `BCryptPasswordEncoder.encode()`.
6. **Repository**: New `User` entity with `Role.USER` is saved via `UserRepository.save()`.
7. **DTO Conversion**: `User` entity is converted to `UserResponseDTO` using `convertToDTO()`.
8. **Response**: Returns `201 Created` with user details (excluding password).

**Testing:**
```
POST http://localhost:8080/api/auth/register
Content-Type: application/json

{
    "username": "testuser",
    "email": "test@example.com",
    "password": "password123",
    "fullName": "Test User"
}
```

<img width="532" height="284" alt="image" src="https://github.com/user-attachments/assets/1a961869-1402-45d3-91fd-3d509d52f58b" />

### 2. Login Flow
This flow authenticates a user and returns a JWT token.

1. **HTTP Request**: Client sends `POST http://localhost:8080/api/auth/login` with credentials.
2. **Controller**: `AuthController.login()` receives and validates the `LoginRequestDTO`.
3. **Service Layer**: Controller calls `UserService.login(loginRequest)`.
4. **Authentication**: `AuthenticationManager.authenticate()` verifies credentials using `DaoAuthenticationProvider`.
5. **User Details**: `CustomUserDetailsService.loadUserByUsername()` loads user from database.
6. **Password Verification**: BCrypt compares the hashed password with provided password.
7. **Token Generation**: `JwtTokenProvider.generateToken()` creates JWT with username, issued date, and expiration.
8. **Security Context**: Authentication is stored in `SecurityContextHolder`.
9. **Response**: Returns `200 OK` with JWT token, username, email, and role.

**Testing:**
```
Method: POST
URL: http://localhost:8080/api/auth/login
Body:
{
    "username": "admin",
    "password": "password123"
}
```

<img width="532" height="324" alt="image" src="https://github.com/user-attachments/assets/2ea1d29c-b59f-4eeb-beea-0987096a4ab4" />

### 3. Protected Endpoint Flow
This flow demonstrates how JWT authentication protects API endpoints.

1. **HTTP Request**: Client sends request with `Authorization: Bearer <JWT_TOKEN>` header.
2. **JWT Filter**: `JwtAuthenticationFilter.doFilterInternal()` intercepts the request.
3. **Token Extraction**: `getJwtFromRequest()` extracts token from Authorization header (removes "Bearer " prefix).
4. **Token Validation**: `JwtTokenProvider.validateToken()` verifies token signature and expiration.
5. **User Extraction**: `JwtTokenProvider.getUsernameFromToken()` extracts username from token claims.
6. **Load User**: `CustomUserDetailsService.loadUserByUsername()` loads user details from database.
7. **Set Authentication**: `UsernamePasswordAuthenticationToken` is created and set in `SecurityContextHolder`.
8. **Filter Chain**: Request proceeds to the controller with authenticated user context.
9. **Controller**: Endpoint method executes with access to authenticated user.
10. **Response**: Returns the requested resource or `401 Unauthorized` if token is invalid/missing.

**Testing (Without Token):**
```
GET http://localhost:8080/api/customers
```

<img width="532" height="276" alt="image" src="https://github.com/user-attachments/assets/fea3f140-59be-4e9b-8785-b5050bda877a" />

**Testing (With Token):**
```
GET http://localhost:8080/api/customers
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

<img width="532" height="610" alt="image" src="https://github.com/user-attachments/assets/6ee0df09-130b-4bc2-aea6-aaaeffa8a0a8" />

<img width="531" height="487" alt="image" src="https://github.com/user-attachments/assets/2a0667d5-176c-4f08-8f2d-30d7aabe237e" />

### 4. Authorization Flow (Role-Based Access Control)
This flow demonstrates how role-based authorization restricts access to specific endpoints.

1. **HTTP Request**: Authenticated client sends `POST http://localhost:8080/api/customers` (Admin-only endpoint).
2. **JWT Filter**: Token is validated and user authentication is set (as in Protected Endpoint Flow).
3. **Security Config**: `SecurityFilterChain` checks URL patterns against role requirements:
   - `GET /api/customers/**` → `.authenticated()` (any authenticated user)
   - `POST/PUT/DELETE /api/customers/**` → `.hasRole("ADMIN")` (admin only)
4. **Method Security**: `@PreAuthorize("hasRole('ADMIN')")` annotation on controller method performs additional check.
5. **Role Check**: Spring Security compares user's `GrantedAuthority` (e.g., `ROLE_ADMIN`) with required role.
6. **Access Decision**:
   - **Authorized**: Request proceeds to controller method.
   - **Denied**: Returns `403 Forbidden` response.
7. **Controller**: If authorized, `CustomerRestController.createCustomer()` executes the business logic.
8. **Response**: Returns `201 Created` with new customer, or `403 Forbidden` if role insufficient.

**Testing (USER trying to DELETE):**
```
DELETE http://localhost:8080/api/customers/1
Authorization: Bearer <USER_TOKEN>
```

<img width="533" height="234" alt="image" src="https://github.com/user-attachments/assets/1a03328c-1135-4c8b-9b47-59ace27c8592" />

**Testing (ADMIN can DELETE):**
```
DELETE http://localhost:8080/api/customers/1
Authorization: Bearer <ADMIN_TOKEN>
```

<img width="533" height="176" alt="image" src="https://github.com/user-attachments/assets/6dfe2c87-2c31-411c-b5c1-63ea94c529bc" />
