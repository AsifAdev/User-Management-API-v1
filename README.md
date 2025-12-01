# 👤 User Management API

A full-stack web application demonstrating modern API development with Python Flask backend and vanilla JavaScript frontend.

## 🚀 Features

### 🔐 Authentication System
- **User Registration** - Create new accounts with validation
- **JWT Login** - Secure token-based authentication
- **Password Hashing** - bcrypt encryption for security
- **Token Validation** - Automatic session management

### 👤 Profile Management
- **View Profile** - Display user information
- **Edit Username** - Update username with validation
- **Edit Email** - Change email address
- **Avatar Upload** - Profile picture with image processing
- **Real-time Updates** - Live UI updates after changes

### 📊 Admin Dashboard
- **User Statistics** - Total users, daily registrations
- **Server Logs** - Activity monitoring with filtering
- **Real-time Data** - Auto-refreshing dashboard
- **Log Management** - Categorized activity tracking

### 🛠️ Technical Features
- **RESTful API** - Clean endpoint design
- **SQLite Database** - Portable database solution
- **Image Processing** - Avatar resizing and optimization
- **CORS Support** - Cross-origin resource sharing
- **Error Handling** - Comprehensive error management
- **Input Validation** - Both frontend and backend validation

## 📁 Project Structure

```
user-management-api/
├── backend/
│   ├── app.py              # Flask API server
│   ├── database.py         # Database operations
│   └── users.db           # SQLite database (auto-created)
├── frontend/
│   ├── index.html         # Main HTML page
│   ├── style.css          # Modern CSS styling
│   └── script.js          # JavaScript API client
├── uploads/               # User avatar storage
├── requirements.txt       # Python dependencies
└── README.md             # This file
```
