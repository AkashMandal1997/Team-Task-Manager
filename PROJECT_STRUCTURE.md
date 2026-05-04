# Team Task Manager - Project Structure

## Backend (Spring Boot) Structure

```
backend/
├── src/
│   ├── main/
│   │   ├── java/com/ethara/taskmanager/
│   │   │   ├── TaskManagerApplication.java          # Main entry point
│   │   │   ├── config/
│   │   │   │   ├── JwtConfig.java                   # JWT configuration
│   │   │   │   ├── SecurityConfig.java              # Spring Security config
│   │   │   │   └── CorsConfig.java                  # CORS configuration
│   │   │   ├── controller/
│   │   │   │   ├── AuthController.java              # Auth endpoints (signup, login, me)
│   │   │   │   ├── ProjectController.java           # Project CRUD + member management
│   │   │   │   ├── TaskController.java              # Task CRUD + assignment
│   │   │   │   └── DashboardController.java         # Dashboard stats
│   │   │   ├── service/
│   │   │   │   ├── AuthService.java                 # Auth business logic
│   │   │   │   ├── ProjectService.java              # Project business logic
│   │   │   │   ├── TaskService.java                 # Task business logic
│   │   │   │   ├── UserService.java                 # User operations
│   │   │   │   └── DashboardService.java            # Dashboard aggregations
│   │   │   ├── repository/
│   │   │   │   ├── UserRepository.java              # User DB queries
│   │   │   │   ├── ProjectRepository.java           # Project DB queries
│   │   │   │   ├── ProjectMemberRepository.java     # Membership DB queries
│   │   │   │   └── TaskRepository.java              # Task DB queries
│   │   │   ├── entity/
│   │   │   │   ├── User.java                        # User entity
│   │   │   │   ├── Project.java                     # Project entity
│   │   │   │   ├── ProjectMember.java               # ProjectMember entity (role per project)
│   │   │   │   └── Task.java                        # Task entity
│   │   │   ├── dto/
│   │   │   │   ├── request/
│   │   │   │   │   ├── SignupRequest.java
│   │   │   │   │   ├── LoginRequest.java
│   │   │   │   │   ├── CreateProjectRequest.java
│   │   │   │   │   ├── CreateTaskRequest.java
│   │   │   │   │   └── UpdateTaskRequest.java
│   │   │   │   └── response/
│   │   │   │       ├── AuthResponse.java            # JWT token response
│   │   │   │       ├── UserResponse.java
│   │   │   │       ├── ProjectResponse.java
│   │   │   │       ├── TaskResponse.java
│   │   │   │       └── DashboardResponse.java
│   │   │   ├── exception/
│   │   │   │   ├── GlobalExceptionHandler.java      # Centralized error handling
│   │   │   │   ├── UnauthorizedException.java
│   │   │   │   ├── ForbiddenException.java
│   │   │   │   ├── ResourceNotFoundException.java
│   │   │   │   └── ValidationException.java
│   │   │   ├── security/
│   │   │   │   ├── JwtTokenProvider.java            # JWT generation/validation
│   │   │   │   ├── CustomUserDetailsService.java    # Load user for Spring Security
│   │   │   │   └── JwtAuthenticationFilter.java     # Filter for JWT extraction
│   │   │   └── util/
│   │   │       └── PasswordUtil.java                # BCrypt hashing
│   │   ├── resources/
│   │   │   ├── application.yml                      # Spring Boot config
│   │   │   ├── application-dev.yml                  # Dev-specific config
│   │   │   ├── application-prod.yml                 # Prod-specific config
│   │   │   └── db/migration/
│   │   │       └── V1__init.sql                     # Database schema
│   └── test/
│       └── java/com/ethara/taskmanager/
│           ├── AuthControllerTest.java
│           ├── ProjectServiceTest.java
│           └── TaskServiceTest.java
├── pom.xml                                          # Maven dependencies
├── .env.example                                     # Example env vars
└── README.md                                        # Backend setup instructions

```

## Frontend (React) Structure

```
frontend/
├── src/
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Navbar.jsx
│   │   │   ├── Sidebar.jsx
│   │   │   └── Layout.jsx
│   │   ├── auth/
│   │   │   ├── LoginPage.jsx
│   │   │   ├── SignupPage.jsx
│   │   │   └── PrivateRoute.jsx
│   │   ├── project/
│   │   │   ├── ProjectList.jsx
│   │   │   ├── ProjectDetail.jsx
│   │   │   ├── MemberManagement.jsx
│   │   │   └── AddMemberModal.jsx
│   │   ├── task/
│   │   │   ├── TaskBoard.jsx
│   │   │   ├── TaskCard.jsx
│   │   │   ├── CreateTaskModal.jsx
│   │   │   └── TaskFilter.jsx
│   │   └── dashboard/
│   │       ├── Dashboard.jsx
│   │       ├── StatCard.jsx
│   │       ├── TasksByStatus.jsx
│   │       ├── TasksByUser.jsx
│   │       └── OverdueTasks.jsx
│   ├── services/
│   │   ├── api.js                                   # Axios instance
│   │   ├── authService.js                           # Auth API calls
│   │   ├── projectService.js                        # Project API calls
│   │   ├── taskService.js                           # Task API calls
│   │   └── dashboardService.js                      # Dashboard API calls
│   ├── context/
│   │   ├── AuthContext.jsx                          # Auth state management
│   │   └── AppContext.jsx                           # Global app state
│   ├── hooks/
│   │   ├── useAuth.js                               # Auth hook
│   │   ├── useProject.js                            # Project hook
│   │   └── useTask.js                               # Task hook
│   ├── pages/
│   │   ├── HomePage.jsx
│   │   ├── LoginPage.jsx
│   │   ├── SignupPage.jsx
│   │   ├── ProjectsPage.jsx
│   │   ├── ProjectDetailPage.jsx
│   │   ├── DashboardPage.jsx
│   │   └── NotFoundPage.jsx
│   ├── styles/
│   │   ├── globals.css
│   │   ├── variables.css
│   │   └── components.css
│   ├── App.jsx                                      # Main app with router
│   ├── main.jsx                                     # Vite entry point
│   └── index.css
├── public/
│   └── favicon.ico
├── .env.example                                     # Example env vars
├── vite.config.js
├── package.json
└── README.md                                        # Frontend setup instructions
```

## Environment Variables

### Backend (.env or system env)
```
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/taskmanager
SPRING_DATASOURCE_USERNAME=postgres
SPRING_DATASOURCE_PASSWORD=yourpassword
JWT_SECRET=your-super-secret-jwt-key-min-32-chars
FRONTEND_URL=http://localhost:5173
PORT=8080
```

### Frontend (.env or .env.local)
```
VITE_API_BASE_URL=http://localhost:8080/api
```

## Folder Organization Rules

### Backend Java Packages Explained
- **entity/**: Database entities (JPA annotations)
- **repository/**: Data access layer (Spring Data JPA)
- **service/**: Business logic, validations, RBAC checks
- **controller/**: REST endpoints (request→service→response)
- **dto/**: Request/Response objects (never expose entities directly)
- **exception/**: Custom exceptions and global error handler
- **security/**: JWT, authentication filters, user details
- **config/**: Spring configuration beans
- **util/**: Utility functions (password hashing, etc.)

### Frontend React Folder Explained
- **components/**: Reusable UI components (organized by feature)
- **pages/**: Full-page components (map to routes)
- **services/**: API client calls (encapsulates backend communication)
- **context/**: React Context for state (auth, global app state)
- **hooks/**: Custom React hooks for logic reuse
- **styles/**: Global and component CSS

## Key Principles

1. **Separation of Concerns**: Entity ≠ DTO. Service contains business logic. Controller only orchestrates.
2. **Security First**: Encrypt passwords. Validate in service layer. Check RBAC before DB operations.
3. **Error Handling**: Centralized exception handler. Standard error response format.
4. **Configuration**: Use application.yml for Spring config. Use .env for secrets.
5. **Testing**: Write tests for service layer (business logic) and integration tests for APIs.
6. **API Versioning**: Optional but recommended for future changes (e.g., /api/v1/...).

## Development Workflow

1. **Design**: Plan entity relationships and API contract first.
2. **Backend First**: Write entity → repository → service → controller.
3. **Test Backend**: Use Postman or curl to verify APIs.
4. **Frontend**: Build UI components and integrate with API service layer.
5. **End-to-End Test**: Full flow in local environment.
6. **Deploy**: Push to Railway after all tests pass.
