# AI SaaS - Intelligent SQL Query Chatbot

An AI-powered SaaS application that bridges natural language and databases. Users can connect their MySQL databases and ask questions in plain English, which are automatically converted to SQL queries using OpenAI's GPT models.

---

## Overview

This platform enables seamless interaction between users and databases through an intelligent chatbot interface. Instead of writing SQL manually, users can describe what data they need in natural language, and the system generates and executes the appropriate SQL queries. It's designed for B2B use cases where non-technical stakeholders need database access without SQL expertise.

---

## Features

- **User Authentication**: Secure JWT-based authentication with role-based access (user/admin)
- **Database Configuration**: Connect and manage multiple MySQL database connections
- **AI-Powered Query Generation**: Uses OpenAI GPT-4 to convert natural language questions to SQL queries
- **Query Management**: Store and manage database-specific query templates
- **Protected Routes**: JWT middleware for secure API access
- **Multi-Database Support**: Handle multiple database connections simultaneously

---

## Tech Stack

- **Backend**: Node.js with Express.js
- **Database**: MongoDB (user & config storage) + MySQL (data source)
- **Authentication**: JWT (JSON Web Tokens)
- **AI Integration**: OpenAI API (GPT-4 mini)
- **Password Security**: bcryptjs for hashing
- **Additional**: CORS support, body-parser, dotenv

---

## Project Structure

```
AI_SAAS/
├── config/              # Configuration files
│   ├── db.js           # MongoDB connection
│   └── dotenv.js       # Environment variables
├── controllers/         # Business logic
│   ├── authController.js       # User registration & login
│   ├── chatbotController.js    # Query handling & execution
│   └── dbConfigController.js   # Database config management
├── middleware/          # Express middleware
│   └── authMiddleware.js       # JWT verification
├── models/             # MongoDB schemas
│   ├── User.js         # User model with roles
│   └── DbConfig.js     # Database configuration model
├── routes/             # API endpoints
│   ├── authRoutes.js        # /auth endpoints
│   ├── chatbotRoutes.js     # /ai endpoints
│   ├── dbConfigRoutes.js    # /config endpoints
│   └── protectedRoutes.js   # Protected routes
├── utils/              # Utility functions
│   ├── generateSQLQuery.js  # OpenAI API integration
│   └── generateToken.js     # JWT token generation
├── server.js           # Express server setup
└── package.json        # Dependencies & scripts
```

---

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MongoDB instance (local or cloud)
- MySQL database(s)
- OpenAI API key

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd AI_SAAS
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the project root:
   ```env
   PORT=5000
   MONGO_URI=mongodb://localhost:27017/ai_saas
   JWT_SECRET=your_jwt_secret_key_here
   OPENAI_API_KEY=your_openai_api_key_here
   ```

4. Start the server:
   ```bash
   npm start
   ```
   
   For development with auto-reload:
   ```bash
   npm run dev
   ```

The server will start on `http://localhost:5000`

---

## API Endpoints

### Authentication
- **POST** `/auth/register` - Register a new user
  ```json
  { "username": "user", "password": "pass" }
  ```

- **POST** `/auth/login` - Login user
  ```json
  { "username": "user", "password": "pass" }
  ```

### Database Configuration
- **POST** `/config/add-db-config` - Add new database connection (Protected)
  ```json
  {
    "uiName": "Production DB",
    "dbName": "myapp",
    "dbUser": "root",
    "dbPassword": "password",
    "dbHost": "localhost",
    "dbPort": 3306,
    "dbQueries": { "schema": "table descriptions" }
  }
  ```

- **PUT** `/config/update-db-queries` - Update database query templates (Protected)

### Chatbot
- **POST** `/ai/chatbot` - Send question to chatbot (Protected)
  ```json
  {
    "questions": "How many users registered last month?",
    "dbConfigId": "config_id_here"
  }
  ```

---

## Authentication

All protected endpoints require a JWT token in the `Authorization` header:
```
Authorization: Bearer <your_jwt_token>
```

---

## How It Works

1. **User Registration & Login**: Create an account and receive a JWT token
2. **Database Configuration**: Configure access to your MySQL database with schema information
3. **Ask Questions**: Send natural language questions to the chatbot
4. **AI Processing**: OpenAI's GPT-4 generates appropriate SQL queries based on the schema
5. **Execution**: Queries are executed against the configured MySQL database
6. **Results**: Data is returned to the user

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `PORT` | Server port (default: 5000) |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret key for JWT signing |
| `OPENAI_API_KEY` | Your OpenAI API key |

---

## Dependencies

- **express**: Web framework
- **mongoose**: MongoDB ODM
- **mysql2**: MySQL database driver
- **jsonwebtoken**: JWT authentication
- **bcryptjs**: Password hashing
- **openai**: OpenAI API client
- **cors**: Cross-origin resource sharing
- **dotenv**: Environment variable management
- **body-parser**: Request body parsing
- **nodemon**: Development auto-reload (dev)

---

## Scripts

- `npm start` - Start the production server
- `npm run dev` - Start development server with auto-reload
- `npm test` - Run tests (not yet configured)

---

## Future Enhancements

- [ ] Support for more database types (PostgreSQL, MongoDB queries)
- [ ] Query validation and optimization
- [ ] Audit logging for database queries
- [ ] Rate limiting for API endpoints
- [ ] Query caching
- [ ] Web UI for database management
- [ ] Advanced query templates and custom prompts

---

## Author

Built by Niranjan Patil

---

## License

ISC
