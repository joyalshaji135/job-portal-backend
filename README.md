# Job Portal Backend

A robust Node.js backend application for a job portal platform, built with Express.js and MongoDB.

## 📋 Table of Contents

- [Job Portal Backend](#job-portal-backend)
  - [📋 Table of Contents](#-table-of-contents)
  - [✨ Features](#-features)
  - [🛠 Tech Stack](#-tech-stack)
  - [📦 Prerequisites](#-prerequisites)
  - [🚀 Installation](#-installation)
  - [⚙️ Configuration](#️-configuration)
  - [🏃 Running the Application](#-running-the-application)
    - [Development Mode](#development-mode)
    - [Production Mode](#production-mode)
  - [📡 API Documentation](#-api-documentation)
    - [Base URL](#base-url)
    - [Authentication Endpoints](#authentication-endpoints)
      - [Register User](#register-user)
      - [Login User](#login-user)
    - [Protected Routes](#protected-routes)
  - [📁 Project Structure](#-project-structure)
  - [🔒 Security](#-security)
    - [Best Practices](#best-practices)
  - [🧪 Testing](#-testing)
  - [🤝 Contributing](#-contributing)
  - [📝 License](#-license)
  - [👥 Authors](#-authors)
  - [🙏 Acknowledgments](#-acknowledgments)
  - [📞 Support](#-support)

## ✨ Features

- User authentication and authorization with JWT
- Secure password hashing with bcrypt
- Session management
- File upload support (resumes, documents)
- RESTful API architecture
- MongoDB database integration
- CORS enabled for cross-origin requests
- Passport.js authentication strategies

## 🛠 Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js 4.17.1
- **Database**: MongoDB with Mongoose ODM 5.11.11
- **Authentication**: 
  - Passport.js (Local & JWT strategies)
  - JSON Web Tokens (jsonwebtoken 8.5.1)
  - bcrypt 5.0.0 for password hashing
- **Session Management**: express-session with connect-mongo
- **File Handling**: Multer
- **Other Dependencies**: 
  - cors for Cross-Origin Resource Sharing
  - dotenv for environment variables
  - body-parser for request parsing

## 📦 Prerequisites

Before running this application, make sure you have:

- Node.js (v12.x or higher)
- npm or yarn package manager
- MongoDB Atlas account or local MongoDB installation
- A code editor (VS Code recommended)

## 🚀 Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd job-portal-backend
```

2. Install dependencies:
```bash
npm install
```

## ⚙️ Configuration

1. Create a `.env` file in the root directory:
```env
MONGO_URL=mongodb+srv://your-username:your-password@cluster0.xxxxx.mongodb.net/
DB_NAME=job-portal
PORT=8080
JWT_SECRET=your-secure-jwt-secret-key-here
```

2. Update the MongoDB connection string with your credentials:
   - Replace `your-username` with your MongoDB username
   - Replace `your-password` with your MongoDB password
   - Replace the cluster URL with your MongoDB Atlas cluster URL

3. **Important Security Note**: 
   - Never commit the `.env` file to version control
   - Use a strong, random JWT secret key
   - Keep your database credentials secure

## 🏃 Running the Application

### Development Mode

```bash
npm run dev
```

This will start the server with nodemon, which automatically restarts on file changes.

### Production Mode

```bash
node server.js
```

The server will start on the port specified in your `.env` file (default: 8080).

You should see:
```
Server running on http://localhost:8080
Database connected successfully
```

## 📡 API Documentation

### Base URL
```
http://localhost:8080
```

### Authentication Endpoints

#### Register User
```http
POST /api/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "securePassword123",
  "name": "John Doe"
}
```

#### Login User
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

### Protected Routes

All protected routes require a JWT token in the Authorization header:
```
Authorization: Bearer <your-jwt-token>
```

*(Add more API endpoints as per your application structure)*

## 📁 Project Structure

```
job-portal-backend/
├── node_modules/
├── models/              # Mongoose models
├── routes/              # Express routes
├── controllers/         # Route controllers
├── middleware/          # Custom middleware
├── config/              # Configuration files
├── uploads/             # Uploaded files directory
├── .env                 # Environment variables (not in git)
├── .gitignore          # Git ignore file
├── server.js           # Application entry point
├── package.json        # Project dependencies
└── README.md           # Project documentation
```

## 🔒 Security

- Passwords are hashed using bcrypt before storage
- JWT tokens for secure authentication
- Session management with secure cookies
- Environment variables for sensitive data
- CORS configured for controlled access
- Input validation and sanitization recommended

### Best Practices

1. Always use HTTPS in production
2. Keep dependencies updated
3. Implement rate limiting
4. Add input validation middleware
5. Use helmet.js for security headers
6. Implement proper error handling
7. Add logging for monitoring

## 🧪 Testing

```bash
npm test
```

*(Note: Tests need to be implemented)*

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the ISC License.

## 👥 Authors

- Your Name - Initial work

## 🙏 Acknowledgments

- Express.js community
- MongoDB documentation
- Passport.js authentication library

## 📞 Support

For support, email support@jobportal.com or open an issue in the repository.

---

**Note**: Remember to update your MongoDB credentials and JWT secret before deploying to production. Never expose your `.env` file publicly.