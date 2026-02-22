# PrepIntel – Full Backend Integration Guide
## (Universal Prompt for AI Assistants)

---

## 🧠 PROJECT OVERVIEW

**Project Name:** PrepIntel  
**Description:** An AI-powered exam preparation platform for Indian competitive exams (JEE Advanced, JEE Main, NEET, CET). It has two sides: a **Student Portal** and an **Admin Panel**.

**Tech Stack:**
- **Frontend:** React (Vite), TailwindCSS, Recharts, Framer Motion, React Router v6, Lucide React
- **Backend:** Node.js + Express.js
- **Database:** MySQL (using `mysql2` npm package)
- **Auth:** JWT (jsonwebtoken) + bcryptjs for password hashing
- **Frontend runs on:** `http://localhost:5173`
- **Backend runs on:** `http://localhost:5000`

---

## 📁 PROJECT STRUCTURE

```
Loop/
├── client/                          # React Frontend (Vite)
│   └── src/
│       ├── App.jsx                  # Router + all routes
│       ├── pages/
│       │   ├── Auth.jsx             # Login + Sign Up page
│       │   ├── Dashboard.jsx        # Student home dashboard
│       │   ├── DashboardLayout.jsx  # Layout wrapper with sidebar
│       │   ├── Analytics.jsx        # Student performance analytics
│       │   ├── AIInsights.jsx       # Student AI recommendations
│       │   ├── DailyTestsHome.jsx   # Test-taking interface (home/test/result/review)
│       │   ├── Streak.jsx           # Student streak tracker
│       │   ├── Notifications.jsx    # Student notifications
│       │   ├── Settings.jsx         # Student settings & profile
│       │   └── admin/
│       │       ├── AdminLayout.jsx      # Admin layout/sidebar
│       │       ├── AdminDashboard.jsx   # Admin overview + charts
│       │       ├── Students.jsx         # Student management table
│       │       ├── Batches.jsx          # Batch comparison page
│       │       ├── Tests.jsx            # Test creation & management
│       │       ├── QuestionBank.jsx     # Question management
│       │       └── AIInsights.jsx       # Admin AI analytics
│       ├── services/
│       │   └── authService.js      # Currently uses localStorage (NEEDS REAL API)
│       └── components/             # Shared components
│
└── server/                         # Node.js + Express Backend
    └── src/
        ├── server.js               # Entry point (Express app, port 5000)
        ├── config/                 # DB config goes here
        ├── models/                 # MySQL schema/query files go here
        ├── controllers/            # Business logic handlers go here
        ├── routes/                 # API route definitions go here
        ├── middleware/             # Auth middleware (JWT verification) goes here
        └── services/              # Optional service layer
```

---

## 🗄️ MYSQL DATABASE SCHEMA

Create a database named `prepintel_db`. Below are all the tables needed:

```sql
CREATE DATABASE IF NOT EXISTS prepintel_db;
USE prepintel_db;

-- 1. USERS (Students)
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,           -- bcrypt hashed
  desired_batch ENUM('JEE Advanced', 'JEE Main', 'NEET', 'CET') NOT NULL,
  role ENUM('student', 'admin') DEFAULT 'student',
  avatar_initials VARCHAR(5),               -- e.g. 'AR' for Arjun Reddy
  streak INT DEFAULT 0,
  tests_taken INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- 2. ADMIN USERS (separate for safety)
CREATE TABLE admins (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,           -- bcrypt hashed
  role VARCHAR(50) DEFAULT 'SUPER-ADMIN',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Default admin (password: admin123)
INSERT INTO admins (name, email, password, role) VALUES 
('Admin User', 'admin@example.com', '$2a$10$HASH_OF_admin123', 'SUPER-ADMIN');

-- 3. BATCHES
CREATE TABLE batches (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name ENUM('JEE Advanced', 'JEE Main', 'NEET', 'CET') UNIQUE NOT NULL,
  description VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO batches (name) VALUES ('JEE Advanced'), ('JEE Main'), ('NEET'), ('CET');

-- 4. TESTS
CREATE TABLE tests (
  id INT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(200) NOT NULL,
  type ENUM('Full Syllabus', 'Topic Test', 'Practice Test', 'Daily Test') DEFAULT 'Topic Test',
  batch_id INT,                              -- which batch this test is for
  scheduled_date DATE,
  duration_minutes INT DEFAULT 60,
  total_questions INT DEFAULT 30,
  total_marks INT DEFAULT 120,
  status ENUM('Draft', 'Scheduled', 'Active', 'Completed') DEFAULT 'Draft',
  marking_correct INT DEFAULT 4,            -- marks per correct answer
  marking_incorrect INT DEFAULT -1,         -- marks per incorrect answer
  instructions TEXT,
  created_by INT,                           -- admin id
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (batch_id) REFERENCES batches(id) ON DELETE SET NULL,
  FOREIGN KEY (created_by) REFERENCES admins(id) ON DELETE SET NULL
);

-- 5. QUESTIONS
CREATE TABLE questions (
  id INT AUTO_INCREMENT PRIMARY KEY,
  test_id INT,                              -- optional: linked to specific test
  subject ENUM('Mathematics', 'Physics', 'Chemistry', 'Biology') NOT NULL,
  topic VARCHAR(100),
  question_text TEXT NOT NULL,
  option_a VARCHAR(500) NOT NULL,
  option_b VARCHAR(500) NOT NULL,
  option_c VARCHAR(500) NOT NULL,
  option_d VARCHAR(500) NOT NULL,
  correct_option ENUM('A', 'B', 'C', 'D') NOT NULL,
  difficulty ENUM('Easy', 'Medium', 'Hard') DEFAULT 'Medium',
  times_used INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (test_id) REFERENCES tests(id) ON DELETE SET NULL
);

-- 6. TEST ATTEMPTS (when a student starts a test)
CREATE TABLE test_attempts (
  id INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL,
  test_id INT NOT NULL,
  started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  submitted_at TIMESTAMP NULL,
  time_taken_seconds INT,
  score INT DEFAULT 0,
  total_marks INT,
  accuracy DECIMAL(5,2),                   -- percentage e.g. 78.50
  correct_count INT DEFAULT 0,
  incorrect_count INT DEFAULT 0,
  skipped_count INT DEFAULT 0,
  tab_switches INT DEFAULT 0,
  status ENUM('in_progress', 'submitted', 'timeout') DEFAULT 'in_progress',
  FOREIGN KEY (student_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (test_id) REFERENCES tests(id) ON DELETE CASCADE
);

-- 7. STUDENT ANSWERS (per-question response for each attempt)
CREATE TABLE student_answers (
  id INT AUTO_INCREMENT PRIMARY KEY,
  attempt_id INT NOT NULL,
  question_id INT NOT NULL,
  selected_option ENUM('A', 'B', 'C', 'D') NULL,   -- NULL = skipped
  is_correct BOOLEAN,
  time_spent_seconds INT,
  is_marked_for_review BOOLEAN DEFAULT FALSE,
  FOREIGN KEY (attempt_id) REFERENCES test_attempts(id) ON DELETE CASCADE,
  FOREIGN KEY (question_id) REFERENCES questions(id) ON DELETE CASCADE
);

-- 8. STUDENT PERFORMANCE SUMMARY (aggregated for dashboard charts)
CREATE TABLE student_performance (
  id INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL UNIQUE,
  overall_accuracy DECIMAL(5,2) DEFAULT 0,
  math_accuracy DECIMAL(5,2) DEFAULT 0,
  physics_accuracy DECIMAL(5,2) DEFAULT 0,
  chemistry_accuracy DECIMAL(5,2) DEFAULT 0,
  biology_accuracy DECIMAL(5,2) DEFAULT 0,
  avg_time_per_question_seconds INT DEFAULT 0,
  total_tests_taken INT DEFAULT 0,
  current_streak INT DEFAULT 0,
  best_streak INT DEFAULT 0,
  rank_prediction VARCHAR(50),             -- e.g. 'Top 100', '1500-2000'
  risk_level ENUM('Low', 'Medium', 'High') DEFAULT 'Low',
  last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (student_id) REFERENCES users(id) ON DELETE CASCADE
);

-- 9. NOTIFICATIONS
CREATE TABLE notifications (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT,                             -- NULL = broadcast to all
  type ENUM('test_result', 'new_test', 'system', 'achievement') DEFAULT 'system',
  title VARCHAR(200) NOT NULL,
  message TEXT,
  is_read BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- 10. QUESTION ANALYTICS (aggregated stats per question)
CREATE TABLE question_analytics (
  id INT AUTO_INCREMENT PRIMARY KEY,
  question_id INT NOT NULL UNIQUE,
  total_attempts INT DEFAULT 0,
  correct_attempts INT DEFAULT 0,
  error_rate DECIMAL(5,2) DEFAULT 0,       -- percentage
  avg_time_seconds INT DEFAULT 0,
  last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (question_id) REFERENCES questions(id) ON DELETE CASCADE
);
```

---

## 🔗 COMPLETE REST API SPECIFICATION

### Base URL: `http://localhost:5000/api`

---

### 🔐 AUTH ROUTES (`/api/auth`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/auth/register` | Student registration | No |
| POST | `/auth/login` | Student login | No |
| POST | `/auth/admin/login` | Admin login | No |
| GET | `/auth/me` | Get current logged-in user's profile | Yes (JWT) |

**POST `/auth/register` Request Body:**
```json
{
  "name": "Arjun Reddy",
  "email": "arjun@example.com",
  "password": "securepassword",
  "desiredBatch": "JEE Advanced"
}
```

**POST `/auth/register` Response:**
```json
{
  "token": "JWT_TOKEN_HERE",
  "user": {
    "id": 1,
    "name": "Arjun Reddy",
    "email": "arjun@example.com",
    "desiredBatch": "JEE Advanced",
    "role": "student"
  }
}
```

**POST `/auth/login` Request Body:**
```json
{ "email": "arjun@example.com", "password": "securepassword" }
```

**POST `/auth/admin/login` Request Body:**
```json
{ "email": "admin@example.com", "password": "admin123" }
```

---

### 👨‍🎓 STUDENT ROUTES (`/api/students`) — Admin Only

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/students` | Get all students (with filters: batch, riskLevel, search) |
| GET | `/students/:id` | Get single student profile |
| PUT | `/students/:id` | Update student info |
| DELETE | `/students/:id` | Delete student account |
| DELETE | `/students/bulk` | Delete multiple students (body: `{ ids: [1,2,3] }`) |
| GET | `/students/:id/performance` | Get detailed performance of a student |
| GET | `/students/:id/tests` | Get all test attempts for a student |

**GET `/students` Query Params:** `?batch=JEE+Advanced&riskLevel=High&search=Arjun&page=1&limit=20`

**GET `/students` Response:**
```json
{
  "students": [
    {
      "id": 1,
      "name": "Arjun Reddy",
      "email": "arjun@example.com",
      "batch": "JEE Advanced",
      "accuracy": 92,
      "improvement": "+12%",
      "riskLevel": "Low",
      "rankPrediction": "Top 100",
      "avatar": "AR",
      "testsTaken": 45,
      "streak": 45,
      "weakTopics": ["Integration", "Thermodynamics"]
    }
  ],
  "total": 100,
  "page": 1
}
```

---

### 📚 BATCH ROUTES (`/api/batches`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/batches` | Get all batches with stats |
| GET | `/batches/:id` | Get single batch detail |
| GET | `/batches/comparison` | Get multi-batch comparison data for charts |

**GET `/batches` Response:**
```json
{
  "batches": [
    {
      "id": 1,
      "name": "JEE Advanced",
      "students": 1240,
      "avgAccuracy": 76.4,
      "engagementScore": 82,
      "topPerformer": "Arjun Reddy",
      "weakestSubject": "Physics",
      "strongestSubject": "Mathematics",
      "atRisk": 156,
      "improvement": "+8.2%"
    }
  ]
}
```

---

### 📝 TEST ROUTES (`/api/tests`)

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/tests` | Get all tests (admin: all; student: assigned to their batch) | Yes |
| GET | `/tests/:id` | Get single test with questions | Yes |
| POST | `/tests` | Create a new test | Admin |
| PUT | `/tests/:id` | Update a test | Admin |
| DELETE | `/tests/:id` | Delete a test | Admin |
| GET | `/tests/:id/results` | Get all student results for a test | Admin |
| POST | `/tests/:id/attempt` | Student starts a test attempt | Student |
| POST | `/tests/:id/submit` | Student submits completed test | Student |

**POST `/tests` Request Body:**
```json
{
  "title": "JEE Advanced Mock #5",
  "type": "Full Syllabus",
  "batchId": 1,
  "scheduledDate": "2025-03-10",
  "durationMinutes": 180,
  "totalQuestions": 60,
  "totalMarks": 240,
  "markingCorrect": 4,
  "markingIncorrect": -1,
  "instructions": "Do not switch tabs.",
  "questionIds": [1, 2, 3, 45, 67]
}
```

**POST `/tests/:id/submit` Request Body:**
```json
{
  "attemptId": 12,
  "answers": [
    { "questionId": 1, "selectedOption": "B", "timeSpentSeconds": 45 },
    { "questionId": 2, "selectedOption": null, "timeSpentSeconds": 0 },
    { "questionId": 3, "selectedOption": "A", "timeSpentSeconds": 32 }
  ],
  "tabSwitches": 0,
  "totalTimeSeconds": 943
}
```

**POST `/tests/:id/submit` Response:**
```json
{
  "score": 45,
  "totalMarks": 60,
  "accuracy": 80,
  "correct": 11,
  "incorrect": 2,
  "skipped": 2,
  "timeTakenSeconds": 943,
  "weakAreas": [
    { "subject": "Mathematics", "errorRate": 25 }
  ]
}
```

---

### ❓ QUESTION BANK ROUTES (`/api/questions`)

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/questions` | Get all questions (filters: subject, difficulty, batch, search) | Admin |
| GET | `/questions/:id` | Get single question | Admin |
| POST | `/questions` | Add single question | Admin |
| POST | `/questions/bulk` | Bulk import questions (from Excel parse result) | Admin |
| PUT | `/questions/:id` | Update a question | Admin |
| DELETE | `/questions/:id` | Delete a question | Admin |
| GET | `/questions/analytics` | Get question analytics (errorRate, avgTime, etc.) | Admin |

**POST `/questions` Request Body:**
```json
{
  "subject": "Physics",
  "topic": "Thermodynamics",
  "questionText": "Which law states energy cannot be created?",
  "optionA": "First Law",
  "optionB": "Second Law",
  "optionC": "Third Law",
  "optionD": "Zeroth Law",
  "correctOption": "A",
  "difficulty": "Medium",
  "testId": null
}
```

---

### 📊 DASHBOARD & ANALYTICS ROUTES (`/api/analytics`)

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/analytics/admin/overview` | Admin dashboard stats (total students, accuracy, at-risk count, etc.) | Admin |
| GET | `/analytics/admin/performance-trend` | Monthly accuracy/student/test data for line chart | Admin |
| GET | `/analytics/admin/subject-accuracy` | Subject-wise accuracy for bar chart | Admin |
| GET | `/analytics/admin/batch-accuracy` | Batch-wise accuracy for bar chart | Admin |
| GET | `/analytics/admin/weak-topics` | Top weak topics across platform | Admin |
| GET | `/analytics/admin/at-risk` | List of at-risk students with reasons | Admin |
| GET | `/analytics/admin/risk-distribution` | Risk distribution per batch for AI Insights chart | Admin |
| GET | `/analytics/student/me` | Current student's personal performance summary | Student |
| GET | `/analytics/student/score-trend` | Student's score across last N tests | Student |
| GET | `/analytics/student/subject-accuracy` | Student's subject-wise accuracy | Student |

---

### 🔔 NOTIFICATIONS ROUTES (`/api/notifications`)

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/notifications` | Get all notifications for current user | Student |
| PUT | `/notifications/:id/read` | Mark notification as read | Student |
| POST | `/notifications` | Create a notification (admin broadcast) | Admin |

---

## ⚙️ BACKEND IMPLEMENTATION INSTRUCTIONS

### 1. Database Connection (`server/src/config/db.js`)

```javascript
const mysql = require('mysql2/promise');

const pool = mysql.createPool({
  host: process.env.DB_HOST || 'localhost',
  user: process.env.DB_USER || 'root',
  password: process.env.DB_PASSWORD || '',
  database: process.env.DB_NAME || 'prepintel_db',
  waitForConnections: true,
  connectionLimit: 10,
  queueLimit: 0
});

module.exports = pool;
```

### 2. Environment Variables (`server/.env`)

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=prepintel_db
JWT_SECRET=prepintel_super_secret_key_2025
JWT_EXPIRES_IN=7d
PORT=5000
```

### 3. JWT Middleware (`server/src/middleware/auth.js`)

```javascript
const jwt = require('jsonwebtoken');

const protect = (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({ message: 'No token provided' });
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch {
    res.status(401).json({ message: 'Invalid token' });
  }
};

const adminOnly = (req, res, next) => {
  if (req.user?.role !== 'admin') return res.status(403).json({ message: 'Admin access required' });
  next();
};

module.exports = { protect, adminOnly };
```

### 4. Auth Controller (`server/src/controllers/authController.js`)

```javascript
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
const db = require('../config/db');

exports.register = async (req, res) => {
  try {
    const { name, email, password, desiredBatch } = req.body;
    const [existing] = await db.query('SELECT id FROM users WHERE email = ?', [email]);
    if (existing.length) return res.status(400).json({ message: 'Email already registered' });

    const hashedPassword = await bcrypt.hash(password, 10);
    const initials = name.split(' ').map(n => n[0]).join('').toUpperCase().slice(0, 2);
    
    const [result] = await db.query(
      'INSERT INTO users (name, email, password, desired_batch, avatar_initials) VALUES (?, ?, ?, ?, ?)',
      [name, email, hashedPassword, desiredBatch, initials]
    );

    // Create default performance record
    await db.query('INSERT INTO student_performance (student_id) VALUES (?)', [result.insertId]);

    const token = jwt.sign(
      { id: result.insertId, email, role: 'student' },
      process.env.JWT_SECRET,
      { expiresIn: process.env.JWT_EXPIRES_IN }
    );

    res.status(201).json({ token, user: { id: result.insertId, name, email, desiredBatch, role: 'student' } });
  } catch (err) {
    res.status(500).json({ message: 'Server error', error: err.message });
  }
};

exports.login = async (req, res) => {
  try {
    const { email, password } = req.body;
    const [users] = await db.query('SELECT * FROM users WHERE email = ?', [email]);
    if (!users.length) return res.status(401).json({ message: 'Invalid credentials' });

    const user = users[0];
    const isMatch = await bcrypt.compare(password, user.password);
    if (!isMatch) return res.status(401).json({ message: 'Invalid credentials' });

    const token = jwt.sign(
      { id: user.id, email: user.email, role: 'student' },
      process.env.JWT_SECRET,
      { expiresIn: process.env.JWT_EXPIRES_IN }
    );

    res.json({ token, user: { id: user.id, name: user.name, email: user.email, desiredBatch: user.desired_batch } });
  } catch (err) {
    res.status(500).json({ message: 'Server error', error: err.message });
  }
};

exports.adminLogin = async (req, res) => {
  try {
    const { email, password } = req.body;
    const [admins] = await db.query('SELECT * FROM admins WHERE email = ?', [email]);
    if (!admins.length) return res.status(401).json({ message: 'Invalid admin credentials' });

    const admin = admins[0];
    const isMatch = await bcrypt.compare(password, admin.password);
    if (!isMatch) return res.status(401).json({ message: 'Invalid admin credentials' });

    const token = jwt.sign(
      { id: admin.id, email: admin.email, role: 'admin' },
      process.env.JWT_SECRET,
      { expiresIn: process.env.JWT_EXPIRES_IN }
    );

    res.json({ token, admin: { id: admin.id, name: admin.name, email: admin.email, role: admin.role } });
  } catch (err) {
    res.status(500).json({ message: 'Server error', error: err.message });
  }
};
```

### 5. Updated Server Entry (`server/src/server.js`)

```javascript
const express = require('express');
const cors = require('cors');
require('dotenv').config();

const app = express();
app.use(cors({ origin: 'http://localhost:5173' }));
app.use(express.json());

// Routes
app.use('/api/auth', require('./routes/authRoutes'));
app.use('/api/students', require('./routes/studentRoutes'));
app.use('/api/batches', require('./routes/batchRoutes'));
app.use('/api/tests', require('./routes/testRoutes'));
app.use('/api/questions', require('./routes/questionRoutes'));
app.use('/api/analytics', require('./routes/analyticsRoutes'));
app.use('/api/notifications', require('./routes/notificationRoutes'));

app.get('/', (req, res) => res.send('PrepIntel API Running 🚀'));
app.listen(process.env.PORT || 5000, () => console.log(`Server running on port ${process.env.PORT || 5000}`));
```

---

## 📡 FRONTEND API SERVICE LAYER

### Create `client/src/services/api.js` (Base Axios config):

```javascript
import axios from 'axios';

const api = axios.create({
  baseURL: 'http://localhost:5000/api',
  headers: { 'Content-Type': 'application/json' }
});

// Attach JWT token to every request automatically
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

// Handle 401 (logout on token expire)
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      localStorage.clear();
      window.location.href = '/';
    }
    return Promise.reject(error);
  }
);

export default api;
```

### Replace `client/src/services/authService.js`:

```javascript
import api from './api';

export const registerUser = async (userData) => {
  const { data } = await api.post('/auth/register', userData);
  localStorage.setItem('token', data.token);
  localStorage.setItem('user', JSON.stringify(data.user));
  return data;
};

export const loginUser = async (email, password) => {
  const { data } = await api.post('/auth/login', { email, password });
  localStorage.setItem('token', data.token);
  localStorage.setItem('user', JSON.stringify(data.user));
  return data;
};

export const adminLogin = async (email, password) => {
  const { data } = await api.post('/auth/admin/login', { email, password });
  localStorage.setItem('token', data.token);
  localStorage.setItem('isAdmin', 'true');
  localStorage.setItem('user', JSON.stringify(data.admin));
  return data;
};

export const logoutUser = () => {
  localStorage.clear();
};

export const getCurrentUser = () => JSON.parse(localStorage.getItem('user'));
```

### Create `client/src/services/studentService.js`:

```javascript
import api from './api';

export const getAllStudents = (params) => api.get('/students', { params });
export const getStudent = (id) => api.get(`/students/${id}`);
export const deleteStudent = (id) => api.delete(`/students/${id}`);
export const deleteBulkStudents = (ids) => api.delete('/students/bulk', { data: { ids } });
export const getStudentPerformance = (id) => api.get(`/students/${id}/performance`);
```

### Create `client/src/services/testService.js`:

```javascript
import api from './api';

export const getAllTests = () => api.get('/tests');
export const getTest = (id) => api.get(`/tests/${id}`);
export const createTest = (data) => api.post('/tests', data);
export const deleteTest = (id) => api.delete(`/tests/${id}`);
export const startTestAttempt = (testId) => api.post(`/tests/${testId}/attempt`);
export const submitTest = (testId, data) => api.post(`/tests/${testId}/submit`, data);
```

### Create `client/src/services/analyticsService.js`:

```javascript
import api from './api';

export const getAdminOverview = () => api.get('/analytics/admin/overview');
export const getPerformanceTrend = () => api.get('/analytics/admin/performance-trend');
export const getBatchAccuracy = () => api.get('/analytics/admin/batch-accuracy');
export const getAtRiskStudents = () => api.get('/analytics/admin/at-risk');
export const getRiskDistribution = () => api.get('/analytics/admin/risk-distribution');
export const getMyPerformance = () => api.get('/analytics/student/me');
export const getMyScoreTrend = () => api.get('/analytics/student/score-trend');
```

---

## 🔄 HOW TO WIRE UP EACH PAGE

### Auth.jsx (Sign Up / Login)
- On **Sign Up submit**: Call `registerUser({ name, email, password, desiredBatch })` → redirect to `/dashboard`
- On **Login submit**: Call `loginUser(email, password)` → redirect to `/dashboard`
- Admin Modal: Call `adminLogin(email, password)` → redirect to `/admin/dashboard`

### Admin Dashboard (`admin/AdminDashboard.jsx`)
- On mount: Call `getAdminOverview()` → replace hardcoded stats
- Call `getPerformanceTrend()` → populate the LineChart
- Call `getBatchAccuracy()` → populate the Batch BarChart

### Admin Students (`admin/Students.jsx`)
- On mount: Call `getAllStudents()` → replace `students` mock array
- On filter change: Re-call with `?batch=X&riskLevel=Y&search=Z`
- On delete: Call `deleteStudent(id)` or `deleteBulkStudents(ids)`

### Admin Batches (`admin/Batches.jsx`)
- On mount: Call `api.get('/batches')` → replace `batches` mock array
- Call `api.get('/batches/comparison')` → populate charts

### Admin Tests (`admin/Tests.jsx`)
- On mount: Call `getAllTests()` → replace `tests` mock array
- On create: Call `createTest(formData)`
- On delete: Call `deleteTest(id)`

### Admin QuestionBank (`admin/QuestionBank.jsx`)
- On mount: Call `api.get('/questions')` with filters
- On add: Call `api.post('/questions', data)`
- On delete: Call `api.delete('/questions/:id')`

### Admin AI Insights (`admin/AIInsights.jsx`)
- On mount: Call `getAtRiskStudents()`, `getRiskDistribution()`, and a declining-alerts endpoint

### DailyTestsHome.jsx (Student test-taking)
- On page load: Call `api.get('/tests?batch=student_batch&status=Active')` → replace hardcoded test data
- On "Start Test": Call `startTestAttempt(testId)` → get `attemptId`
- On "Submit Test": Call `submitTest(testId, { attemptId, answers, tabSwitches, totalTimeSeconds })`
- Display **real results** from the API response

---

## 📦 REQUIRED NPM PACKAGES

### Backend:
```bash
cd server
npm install express cors dotenv mysql2 jsonwebtoken bcryptjs
npm install --save-dev nodemon
```

### Frontend (run these if not installed):
```bash
cd client
npm install axios
```

---

## 🚦 IMPLEMENTATION ORDER (Recommended)

1. ✅ Set up MySQL database and run the schema SQL
2. ✅ Create `.env` file in `server/`
3. ✅ Set up `server/src/config/db.js` (connection pool)
4. ✅ Implement **Auth routes + controller** first (register, login, admin login)
5. ✅ Replace `authService.js` in frontend to use real API
6. ✅ Implement **Students routes** (admin side)
7. ✅ Implement **Tests CRUD routes**
8. ✅ Implement **Questions CRUD routes**
9. ✅ Implement **Analytics routes** (computed queries)
10. ✅ Implement **Test Submit flow** for student side
11. ✅ Wire `DailyTestsHome.jsx` to real test data
12. ✅ Add **Notifications** (last)

---

## 🔐 AUTH FLOW SUMMARY

```
Student:
  Register → POST /api/auth/register → Store JWT in localStorage
  Login    → POST /api/auth/login    → Store JWT in localStorage
  Every API call adds: Authorization: Bearer <token>

Admin:
  Login → POST /api/auth/admin/login → Store JWT (role: 'admin') in localStorage
  Frontend checks localStorage.getItem('isAdmin') === 'true' for admin panel access
  Backend middleware checks req.user.role === 'admin' for protected admin routes
```

---

## ⚠️ KEY NOTES

1. All data currently in the frontend pages (`Students.jsx`, `Tests.jsx`, `Batches.jsx`, etc.) is **hardcoded mock data** in `const arrays`. Every one of these needs to be replaced by a `useEffect` that calls the corresponding API endpoint.
2. The `authService.js` currently uses `localStorage` as a fake database — it must be completely replaced with real API calls.
3. The `DailyTestsHome.jsx` has a complete working test-taking UI. The questions, test metadata, and answer submission all need to come from/go to the backend.
4. All admin pages should have route protection: if `localStorage.getItem('isAdmin')` is not `'true'`, redirect to `/`.
5. Passwords are NEVER stored in plain text — always use `bcrypt.hash()` before storing and `bcrypt.compare()` for verification.
6. The JWT token expires in 7 days by default. Refresh token support can be added later.

---

*Generated for PrepIntel project — React + Node.js + MySQL*
*Backend: `http://localhost:5000` | Frontend: `http://localhost:5173`*
