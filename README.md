# 📄 Resume Builder – Full Stack

A full-stack **Resume Builder web application** that allows users to create, manage, and export professional resumes through a simple and user-friendly web interface.

The application is built using **Java, Spring Boot, MongoDB, HTML, CSS, and JavaScript**. It includes secure authentication, JWT authorization, email verification, password recovery, resume management, resume templates, image upload, resume import/export functionality, and Razorpay payment integration.

## 🚀 Features

### 🔐 Authentication & Security

- User registration
- User login
- JWT-based authentication
- Spring Security integration
- Email verification
- Resend verification email
- Forgot password functionality
- Reset password functionality
- Protected API endpoints
- Password encryption
- JWT authentication filter
- Authentication entry point
- Global exception handling

### 📄 Resume Management

- Create resume
- View saved resumes
- Update resume information
- Delete resume
- Resume data stored in MongoDB
- Resume templates
- Resume import functionality
- Resume export functionality
- User-specific resume management

### 🖼️ Image & File Upload

- Profile image upload
- Cloudinary integration
- Dedicated file upload service
- Secure image/file handling

### 💳 Payment System

- Razorpay payment gateway integration
- Payment controller
- Payment service
- Payment information stored in MongoDB
- Plans/payment page

### 📧 Email Services

- Email verification
- Resend verification email
- Forgot password email
- Password reset email
- SMTP/Brevo integration

### 🎨 Frontend

- Modern home page
- Login page
- Registration page
- Dashboard
- Resume builder interface
- Plans/payment page
- Forgot password page
- Reset password page
- Responsive CSS styling
- JavaScript API integration
- Local Storage based authentication/session handling

---

# 🛠️ Technology Stack

## Backend

- Java
- Spring Boot
- Spring Security
- JWT
- Spring Data MongoDB
- Maven
- Lombok

## Frontend

- HTML5
- CSS3
- JavaScript
- Fetch API / AJAX
- Local Storage

## Database

- MongoDB

## External Services

- Cloudinary – Image/File Upload
- Razorpay – Payment Gateway
- SMTP / Brevo – Email Service

## Development Tools

- Visual Studio Code
- IntelliJ IDEA
- Postman
- Git
- GitHub

---

# 📁 Project Structure

```text
Resume Builder full stack/
│
├── .github/
│   └── modernize/
│       └── java-upgrade/
│           ├── 20260831053312/
│           │   ├── logs/
│           │   ├── plan.md
│           │   └── progress.md
│           │
│           ├── hooks/
│           │   └── scripts/
│           │       ├── recordToolUse.ps1
│           │       └── recordToolUse.sh
│           │
│           └── .gitignore
│
├── .vscode/
│   ├── launch.json
│   ├── setting.json
│   └── settings.json
│
├── frontend/
│   │
│   ├── css/
│   │   ├── auth.css
│   │   └── style.css
│   │
│   ├── js/
│   │   ├── api.js
│   │   ├── auth.js
│   │   ├── dashboard.js
│   │   ├── plans.js
│   │   └── script.js
│   │
│   ├── dashboard.html
│   ├── forgot-password.html
│   ├── index.html
│   ├── login.html
│   ├── plans.html
│   ├── register.html
│   └── reset-password.html
│
└── ResumeBuilder/
    │
    └── resumebuilderapi/
        │
        ├── .mvn/
        │   └── wrapper/
        │       └── maven-wrapper.properties
        │
        ├── src/
        │   │
        │   ├── main/
        │   │   │
        │   │   ├── java/
        │   │   │   │
        │   │   │   └── com/
        │   │   │       └── jai/
        │   │   │           └── resumebuilderapi/
        │   │   │
        │   │   │               ├── config/
        │   │   │               │   ├── CloudinaryConfig.java
        │   │   │               │   ├── MongoConfig.java
        │   │   │               │   └── SecurityConfig.java
        │   │   │               │
        │   │   │               ├── controller/
        │   │   │               │   ├── AuthController.java
        │   │   │               │   ├── EmailController.java
        │   │   │               │   ├── PaymentController.java
        │   │   │               │   ├── ResumeController.java
        │   │   │               │   ├── ResumeImportController.java
        │   │   │               │   └── TemplatesController.java
        │   │   │               │
        │   │   │               ├── document/
        │   │   │               │   ├── Payment.java
        │   │   │               │   ├── Resume.java
        │   │   │               │   └── User.java
        │   │   │               │
        │   │   │               ├── dto/
        │   │   │               │   ├── AuthResponse.java
        │   │   │               │   ├── CreateResumeRequest.java
        │   │   │               │   ├── LoginRequest.java
        │   │   │               │   ├── RegisterRequest.java
        │   │   │               │   └── ResendVerificationRequest.java
        │   │   │               │
        │   │   │               ├── exception/
        │   │   │               │   ├── GlobalExceptionHandler.java
        │   │   │               │   └── ResourceExistsException.java
        │   │   │               │
        │   │   │               ├── repository/
        │   │   │               │   ├── PaymentRepository.java
        │   │   │               │   ├── ResumeRepository.java
        │   │   │               │   └── UserRepository.java
        │   │   │               │
        │   │   │               ├── security/
        │   │   │               │   ├── JwtAuthenticationEntryPoint.java
        │   │   │               │   └── JwtAuthenticationFilter.java
        │   │   │               │
        │   │   │               ├── service/
        │   │   │               │   ├── AuthService.java
        │   │   │               │   ├── EmailService.java
        │   │   │               │   ├── FileUploadService.java
        │   │   │               │   ├── PaymentService.java
        │   │   │               │   ├── ResumeImportService.java
        │   │   │               │   ├── ResumeService.java
        │   │   │               │   └── TemplatesService.java
        │   │   │               │
        │   │   │               ├── util/
        │   │   │               │   ├── AppConstants.java
        │   │   │               │   └── JwtUtil.java
        │   │   │               │
        │   │   │               └── ResumebuilderapiApplication.java
        │   │   │
        │   │   └── resources/
        │   │       ├── static/
        │   │       ├── templates/
        │   │       └── application.properties
        │   │
        │   └── test/
        │
        ├── target/
        │
        ├── .gitattributes
        ├── HELP.md
        ├── mvnw
        ├── mvnw.cmd
        └── pom.xml
```

---

# 🏗️ Application Architecture

The application follows a layered Spring Boot architecture.

```text
                    ┌─────────────────────┐
                    │      Frontend       │
                    │   HTML / CSS / JS   │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │    REST Controllers │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │      Services       │
                    │   Business Logic    │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │    Repositories     │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │      MongoDB        │
                    └─────────────────────┘
```

---

# 🔐 Security Architecture

JWT authentication is implemented using Spring Security.

```text
Client Request
      │
      ▼
JWT Authentication Filter
      │
      ▼
Spring Security
      │
      ▼
Authenticated Request
      │
      ▼
Controller
      │
      ▼
Service
      │
      ▼
Repository
      │
      ▼
MongoDB
```

---

# 📦 Backend Packages

| Package | Description |
|---|---|
| `config` | Cloudinary, MongoDB and Spring Security configuration |
| `controller` | REST API controllers |
| `document` | MongoDB document models |
| `dto` | Request and response DTOs |
| `exception` | Centralized exception handling |
| `repository` | MongoDB repositories |
| `security` | JWT authentication components |
| `service` | Application business logic |
| `util` | Utility and JWT classes |

---

# 🔌 Main Backend Modules

| Module | Purpose |
|---|---|
| `AuthController` | Registration, login and authentication APIs |
| `EmailController` | Email-related APIs |
| `ResumeController` | Resume CRUD operations |
| `ResumeImportController` | Resume import functionality |
| `TemplatesController` | Resume template operations |
| `PaymentController` | Payment APIs |
| `AuthService` | Authentication business logic |
| `EmailService` | Email sending |
| `FileUploadService` | Image/file upload |
| `PaymentService` | Razorpay/payment business logic |
| `ResumeImportService` | Resume import processing |
| `ResumeService` | Resume business logic |
| `TemplatesService` | Template business logic |
| `JwtUtil` | JWT creation and validation |
| `JwtAuthenticationFilter` | JWT request authentication |
| `SecurityConfig` | Spring Security configuration |

---

# 🗄️ Database

The application uses **MongoDB** as the primary database.

### Database

```text
resume-builder-v2
```

### Main MongoDB Documents

```text
User
Resume
Payment
```

MongoDB is accessed through **Spring Data MongoDB** repositories.

---

# 🔑 Authentication Flow

```text
User Registration
        ↓
Email Verification
        ↓
User Login
        ↓
JWT Token Generated
        ↓
Token Stored on Frontend
        ↓
Protected API Request
        ↓
JwtAuthenticationFilter
        ↓
Spring Security
        ↓
Authenticated User
```

---

# 📧 Email Service

Email functionality is handled through:

```text
EmailService.java
EmailController.java
```

### Supported Email Features

- Email verification
- Resend verification email
- Forgot password
- Password reset

SMTP/Brevo configuration is stored in:

```text
src/main/resources/application.properties
```

---

# ☁️ Cloudinary Integration

Cloudinary is used for profile image and file uploads.

### Upload Flow

```text
Frontend
   ↓
Backend
   ↓
FileUploadService
   ↓
Cloudinary
   ↓
Image/File URL
```

Cloudinary configuration is handled through:

```text
CloudinaryConfig.java
```

---

# 💳 Razorpay Payment Integration

Razorpay is integrated for handling payments.

### Payment Components

```text
PaymentController.java
PaymentService.java
Payment.java
PaymentRepository.java
```

### Payment Flow

```text
User Selects Plan
       ↓
Payment Request
       ↓
Razorpay
       ↓
Payment Processing
       ↓
Payment Verification
       ↓
Payment Information
       ↓
MongoDB
```

---

# 🌐 Frontend

The frontend is developed using:

- HTML5
- CSS3
- JavaScript

---

## 📄 Frontend Pages

| Page | Description |
|---|---|
| `index.html` | Home page |
| `login.html` | User login |
| `register.html` | User registration |
| `dashboard.html` | User dashboard |
| `plans.html` | Plans and payment |
| `forgot-password.html` | Forgot password |
| `reset-password.html` | Reset password |

---

## 📜 JavaScript Files

| File | Description |
|---|---|
| `api.js` | Backend API communication |
| `auth.js` | Authentication functionality |
| `dashboard.js` | Dashboard functionality |
| `plans.js` | Plans/payment functionality |
| `script.js` | General frontend functionality |

---

## 🎨 CSS Files

| File | Description |
|---|---|
| `auth.css` | Authentication pages styling |
| `style.css` | Main application styling |

---

# ⚙️ Requirements

Before running the project, install:

- Java JDK
- MongoDB
- Git
- VS Code / IntelliJ IDEA
- Postman
- Modern web browser

### Maven

Maven does not need to be installed globally because the project contains the **Maven Wrapper**.

---

# 🔧 Backend Configuration

Backend configuration file:

```text
ResumeBuilder/resumebuilderapi/src/main/resources/application.properties
```

Example configuration:

```properties
server.port=8080

spring.data.mongodb.uri=mongodb://localhost:27017/resume-builder-v2

# JWT
jwt.secret=YOUR_JWT_SECRET
jwt.expiration=YOUR_JWT_EXPIRATION

# Cloudinary
cloudinary.cloud-name=YOUR_CLOUD_NAME
cloudinary.api-key=YOUR_API_KEY
cloudinary.api-secret=YOUR_API_SECRET

# Razorpay
razorpay.key.id=YOUR_RAZORPAY_KEY_ID
razorpay.key.secret=YOUR_RAZORPAY_KEY_SECRET

# SMTP / Brevo
spring.mail.host=smtp-relay.brevo.com
spring.mail.port=587
spring.mail.username=YOUR_SMTP_USERNAME
spring.mail.password=YOUR_SMTP_PASSWORD
```

> The exact property names should match the configuration used in your project.

---

# 🔒 Security & Environment Variables

**Never upload real credentials to GitHub.**

Do not commit:

```text
JWT Secret
Cloudinary API Secret
Razorpay Secret
SMTP Password
Production MongoDB Credentials
```

Use environment variables or a local configuration file for sensitive information.

Example placeholders:

```text
YOUR_JWT_SECRET
YOUR_CLOUD_NAME
YOUR_API_KEY
YOUR_API_SECRET
YOUR_RAZORPAY_KEY_ID
YOUR_RAZORPAY_KEY_SECRET
YOUR_SMTP_USERNAME
YOUR_SMTP_PASSWORD
```

---

# ▶️ Run the Backend

Open a terminal inside:

```text
ResumeBuilder/resumebuilderapi
```

### Windows

```bash
mvnw.cmd spring-boot:run
```

Or:

```bash
.\mvnw.cmd spring-boot:run
```

### Linux / macOS

```bash
./mvnw spring-boot:run
```

### Using Maven

If Maven is installed:

```bash
mvn spring-boot:run
```

The backend normally runs on:

```text
http://localhost:8080
```

---

# 🌐 Run the Frontend

The frontend is located at:

```text
frontend/
```

Open:

```text
frontend/index.html
```

using **VS Code Live Server** or another local HTTP server.

The frontend API configuration should point to:

```text
http://localhost:8080
```

---

# 🧪 API Testing

The backend APIs can be tested using:

- Postman
- Frontend application
- Browser for suitable endpoints

## Authentication APIs

```http
POST /api/auth/register
POST /api/auth/login
POST /api/auth/verify-email
```

Additional APIs are provided through:

```text
ResumeController
ResumeImportController
TemplatesController
PaymentController
EmailController
```

For protected endpoints:

```http
Authorization: Bearer YOUR_JWT_TOKEN
```

---

# 🏗️ Build the Project

Open terminal in:

```text
ResumeBuilder/resumebuilderapi
```

Run:

```bash
mvnw.cmd clean package
```

The generated build files are placed inside:

```text
target/
```

---

# 🧹 Clean and Rebuild

If you face build-related issues:

```bash
mvnw.cmd clean
```

Then:

```bash
mvnw.cmd clean package
```

---

# 🐛 Troubleshooting

## Port 8080 Already in Use

If the backend shows:

```text
Port 8080 was already in use
```

Windows:

```bash
netstat -ano | findstr :8080
```

Then stop the process:

```bash
taskkill /PID YOUR_PID /F
```

After that, start the application again:

```bash
mvnw.cmd spring-boot:run
```

---

## MongoDB Connection Issue

Make sure MongoDB is running and the connection string is correct:

```text
mongodb://localhost:27017/resume-builder-v2
```

---

## Frontend Cannot Connect to Backend

Check that the backend is running:

```text
http://localhost:8080
```

Also check that the frontend JavaScript API URL points to the same backend.

---

## JWT Authentication Issue

Check:

- JWT secret configuration
- JWT token generation
- Authorization header
- `JwtAuthenticationFilter`
- `SecurityConfig`
- Token expiration

---

# 🚀 Future Enhancements

Possible future improvements:

- Multiple professional resume templates
- Live resume preview
- Drag-and-drop resume sections
- Improved PDF resume generation
- ATS resume score
- AI-powered resume suggestions
- AI job description matching
- Resume keyword analysis
- User profile management
- Admin dashboard
- Docker support
- Cloud deployment
- CI/CD pipeline
- Improved mobile responsiveness

---

# 📌 Project Highlights

## Resume Project Description

> **Resume Builder – Full Stack Web Application**  
> Developed a full-stack resume builder using Java, Spring Boot, MongoDB, HTML, CSS and JavaScript. Implemented JWT-based authentication, email verification, password recovery, resume CRUD operations, Cloudinary image upload, resume import/export, resume templates and Razorpay payment integration.

## Key Technical Highlights

- Built REST APIs using Spring Boot
- Implemented JWT authentication with Spring Security
- Integrated MongoDB using Spring Data MongoDB
- Implemented email verification and password recovery
- Integrated Cloudinary for image uploads
- Integrated Razorpay payment gateway
- Developed frontend using HTML, CSS and JavaScript
- Implemented protected API endpoints
- Implemented resume CRUD operations
- Tested APIs using Postman

---

# 📸 Application Pages

The project contains the following major pages:

```text
Home
Login
Register
Dashboard
Resume Builder
Plans
Forgot Password
Reset Password
```

---

# 🎯 Learning Outcomes

This project demonstrates practical experience with:

- Java backend development
- Spring Boot
- REST API development
- Spring Security
- JWT authentication
- MongoDB
- Database integration
- Frontend development
- API integration
- File upload
- Cloudinary
- Email services
- Payment gateway integration
- Postman API testing
- Git and GitHub

---

# 👨‍💻 Author

## Jai Agrawal

**B.Tech IT Student**

GitHub:

`github.com/jaiagrawal2004`

---

# 📜 License

This project is created for **educational, portfolio, and learning purposes**.

---

# ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.

---

## 📌 Project Summary

**Resume Builder** is a full-stack web application that combines a Java Spring Boot backend with a lightweight HTML/CSS/JavaScript frontend to provide users with a complete platform for creating and managing professional resumes.

The project demonstrates real-world implementation of:

- Authentication
- Authorization
- JWT
- MongoDB
- REST APIs
- Resume CRUD
- File Upload
- Cloudinary
- Email Services
- Resume Templates
- Resume Import/Export
- Razorpay Payment Integration
- Postman API Testing
- Git & GitHub
