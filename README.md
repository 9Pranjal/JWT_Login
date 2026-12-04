
# JWT Login & Profile API

## 1. Project Overview
A full-stack authentication application using React.js, Node.js, Express.js, MongoDB and JWT.

## 2. Technologies Used
- React.js and Tailwind CSS
- Node.js and Express.js
- MongoDB Atlas and Mongoose
- JWT and bcryptjs
- Postman

## 3. Website Screenshots

### 3.1 Login Page
![Login Page](screenshots/01-login-page.png.png)

### 3.2 User Dashboard
![Dashboard](screenshots/02-user-dashboard.png.png)

### 3.3 Logout Functionality
![Logout](screenshots/03-logout.png.png)

### 3.4 Invalid Login
![Invalid Login](screenshots/04-invalid-login.png.png)

## 4. API Testing Using Postman

### 4.1 User Registration API
**POST** `/api/auth/register` — 201 Created

![Registration API](screenshots/05-user-registration.png.png)

### 4.2 User Login API
**POST** `/api/auth/login` — 200 OK

![Login API](screenshots/06-user-login.png.png)

### 4.3 Protected Profile API
**GET** `/api/auth/profile` — 200 OK

![Profile API](screenshots/07-protected-profile.png.png)

## 5. Conclusion
Successfully implemented user registration, password hashing, JWT authentication and protected profile access with a React frontend.
