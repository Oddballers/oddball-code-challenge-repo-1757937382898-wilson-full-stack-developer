# oddball-code-challenge-repo-1757937382898-wilson-full-stack-developer

# Coding Challenge

## Problem Description
Hi Sarah, this challenge is designed for the Full Stack Developer position you are applying for. You will be tasked with building a RESTful API that includes user authentication and database integration. The goal is to demonstrate your full-stack skills by implementing both backend and frontend components.

## Requirements
1. Build a RESTful API using Node.js and Express that allows users to register, log in, and retrieve their profile information.
2. Implement JWT authentication for securing the API endpoints.
3. Design a PostgreSQL database schema for storing user information.
4. Include proper error handling for API requests.
5. Implement security best practices, such as input validation and sanitization.
6. Create a simple React frontend that allows users to register and log in.

## Technical Specifications  
- Use Node.js with Express for the backend.
- Use PostgreSQL for the database.
- Use React for the frontend.
- Ensure the API supports CORS for cross-origin requests.
- The application should be completable in 90 minutes.

## Starter Files

### File 1: `server.js`
```javascript
const express = require('express');
const bodyParser = require('body-parser');
const cors = require('cors');
const jwt = require('jsonwebtoken');
const { Pool } = require('pg');
const app = express();
const port = 3000;

app.use(cors());
app.use(bodyParser.json());

const pool = new Pool({
  user: 'dbuser',
  host: 'localhost',
  database: 'mydb',
  password: 'password',
  port: 5432,
});

// Register endpoint
app.post('/api/register', async (req, res) => {
  const { username, password } = req.body;
  const hashedPassword = password; // Intentionally insecure: hashing should be implemented

  try {
    const result = await pool.query(
      'INSERT INTO users (username, password) VALUES ($1, $2) RETURNING id',
      [username, hashedPassword]
    );
    res.status(201).json({ id: result.rows[0].id });
  } catch (error) {
    res.status(500).json({ error: 'Registration failed.' });
  }
});

// Login endpoint
app.post('/api/login', async (req, res) => {
  const { username, password } = req.body;

  try {
    const result = await pool.query('SELECT * FROM users WHERE username = $1', [username]);
    const user = result.rows[0];

    if (!user || user.password !== password) { // Intentionally insecure: password check should be hashed
      return res.status(401).json({ error: 'Invalid credentials.' });
    }

    const token = jwt.sign({ id: user.id }, 'secretkey', { expiresIn: '1h' });
    res.json({ token });
  } catch (error) {
    res.status(500).json({ error: 'Login failed.' });
  }
});

app.listen(port, () => {
  console.log(`Server running at http://localhost:${port}`);
});
```

### File 2: `db.sql`  
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(50) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL
);
```

### File 3: `App.js`
```javascript
import React, { useState } from 'react';
import axios from 'axios';

const App = () => {
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');
  const [token, setToken] = useState('');

  const register = async () => {
    await axios.post('http://localhost:3000/api/register', { username, password });
    alert('Registration successful');
  };

  const login = async () => {
    const response = await axios.post('http://localhost:3000/api/login', { username, password });
    setToken(response.data.token);
    alert('Login successful');
  };

  return (
    <div>
      <h1>Authentication</h1>
      <input type="text" placeholder="Username" onChange={(e) => setUsername(e.target.value)} />
      <input type="password" placeholder="Password" onChange={(e) => setPassword(e.target.value)} />
      <button onClick={register}>Register</button>
      <button onClick={login}>Login</button>
      {token && <p>Your Token: {token}</p>}
    </div>
  );
}

export default App;
```

## Sample Data
For testing the API, you can use the following sample data for registration:
```
username: testuser
password: testpassword
```

## Evaluation Criteria
- Correct implementation of the REST API.
- Proper use of JWT for authentication.
- Use of PostgreSQL for data storage.
- Implementation of error handling and security best practices.
- Functionality of the React frontend for user registration and login.

## Submission Instructions
Please submit your completed challenge in a zipped folder containing:
- `server.js`
- `db.sql`
- `App.js`
- A README file explaining how to run your application and any other notes you wish to include.

Make sure to include any additional dependencies in your README for the setup.