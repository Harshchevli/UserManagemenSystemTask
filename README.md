# User Management System

A complete User Management System built with React frontend and Node.js/Express backend with MySQL database.

## Features

- **User Registration**: Sign up page for new users
- **Admin Login**: Master admin authentication
- **Dashboard**: Full CRUD operations for user management
- **Protected Routes**: JWT-based authentication
- **Responsive Design**: Clean and simple UI

## Tech Stack

- **Frontend**: React 18, React Router, Axios
- **Backend**: Node.js, Express.js, JWT
- **Database**: MySQL
- **Authentication**: bcryptjs for password hashing

## Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- MySQL Server
- npm or yarn

### Database Setup

1. Install and start MySQL server
2. Create database and tables:
   ```sql
   mysql -u root -p < backend/database.sql
   ```

### Backend Setup

1. Navigate to backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables in `.env`:
   ```
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=your_mysql_password
   DB_NAME=user_management
   JWT_SECRET=your_jwt_secret_key
   PORT=5000
   ```

4. Start the server:
   ```bash
   npm run dev
   ```

### Frontend Setup

1. Navigate to frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the React app:
   ```bash
   npm start
   ```

## Usage

### Default Admin Credentials
- **Username**: admin
- **Password**: admin123

### Application Flow

1. **User Registration** (`http://localhost:3000/`)
   - Users can register with name, email, and password
   - Link to admin login available

2. **Admin Login** (`http://localhost:3000/admin-login`)
   - Admin authentication with default credentials
   - Redirects to dashboard on successful login

3. **Dashboard** (`http://localhost:3000/dashboard`)
   - View all registered users
   - Add new users
   - Edit existing users
   - Delete users
   - Logout functionality

## API Endpoints

### Authentication
- `POST /api/admin/login` - Admin login

### User Management
- `POST /api/users/register` - User registration
- `GET /api/users` - Get all users (protected)
- `POST /api/users` - Create user (protected)
- `PUT /api/users/:id` - Update user (protected)
- `DELETE /api/users/:id` - Delete user (protected)

## Database Schema

### admin table
- id (INT, AUTO_INCREMENT, PRIMARY KEY)
- username (VARCHAR(50), UNIQUE, NOT NULL)
- password (VARCHAR(255), NOT NULL)
- created_at (TIMESTAMP, DEFAULT CURRENT_TIMESTAMP)

### users table
- id (INT, AUTO_INCREMENT, PRIMARY KEY)
- name (VARCHAR(100), NOT NULL)
- email (VARCHAR(100), UNIQUE, NOT NULL)
- password (VARCHAR(255), NOT NULL)
- created_at (TIMESTAMP, DEFAULT CURRENT_TIMESTAMP)

## Security Features

- Password hashing with bcryptjs
- JWT token authentication
- Protected API routes
- Input validation
- CORS enabled for frontend communication

## Project Structure

```
user-management-system/
├── backend/
│   ├── config/
│   │   └── database.js
│   ├── .env
│   ├── database.sql
│   ├── package.json
│   └── server.js
└── frontend/
    ├── public/
    │   └── index.html
    ├── src/
    │   ├── components/
    │   │   └── UserForm.js
    │   ├── pages/
    │   │   ├── AdminLogin.js
    │   │   ├── Dashboard.js
    │   │   └── SignUp.js
    │   ├── utils/
    │   │   └── api.js
    │   ├── App.js
    │   └── index.js
    └── package.json
```