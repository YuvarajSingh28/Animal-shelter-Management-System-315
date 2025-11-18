const express = require('express');
const mysql = require('mysql2');
const cors = require('cors');
const bodyParser = require('body-parser');
const bcrypt = require('bcryptjs');

const app = express();
const PORT = 3000;
const saltRounds = 10;

app.use(cors());
app.use(bodyParser.json());

const db = mysql.createConnection({
  host: 'localhost',
  port: 3306,
  user: 'root',
  password: 'perseus',
  database: 'animal_shelter_db'
});

db.connect(err => {
  if (err) {
    console.error('MySQL connection error:', err);
    process.exit(1);
  }
  console.log('Connected to MySQL database');
});

// Registration endpoint
app.post('/register', (req, res) => {
  const { username, password } = req.body;
  if (!username || !password) return res.status(400).json({ message: 'Username and password required' });

  db.query('SELECT * FROM users WHERE username = ?', [username], (err, results) => {
    if (err) return res.status(500).json({ message: err.message });
    if (results.length > 0) return res.status(400).json({ message: 'Username already exists' });

    bcrypt.hash(password, saltRounds, (err, hash) => {
      if (err) return res.status(500).json({ message: err.message });

      db.query('INSERT INTO users (username, password) VALUES (?, ?)', [username, hash], err => {
        if (err) return res.status(500).json({ message: err.message });
        res.json({ message: 'User registered' });
      });
    });
  });
});

// Login endpoint
app.post('/login', (req, res) => {
  const { username, password } = req.body;
  if (!username || !password) return res.status(400).json({ message: 'Username and password required' });

  db.query('SELECT * FROM users WHERE username = ?', [username], (err, results) => {
    if (err) return res.status(500).json({ message: err.message });
    if (results.length === 0) return res.status(400).json({ message: 'Invalid username or password' });

    bcrypt.compare(password, results[0].password, (err, isMatch) => {
      if (err) return res.status(500).json({ message: err.message });
      if (!isMatch) return res.status(400).json({ message: 'Invalid username or password' });

      res.json({ message: 'Login successful' });
    });
  });
});

// Get Animals
app.get('/animals', (req, res) => {
  db.query('SELECT * FROM Animals', (err, results) => {
    if (err) return res.status(500).json({ message: err.message });
    res.json(results);
  });
});

// Add Animal
app.post('/animals', (req, res) => {
  const { name, species, breed, gender, age, health, arrivalDate } = req.body;
  if (!name || !species || !health || !arrivalDate) {
    return res.status(400).json({ message: 'Required fields missing' });
  }
  db.query(
    'INSERT INTO Animals (name, species, breed, gender, age, health, arrivalDate) VALUES (?, ?, ?, ?, ?, ?, ?)',
    [name, species, breed || null, gender || null, age || null, health, arrivalDate],
    err => {
      if (err) return res.status(500).json({ message: err.message });
      res.json({ message: 'Animal added' });
    }
  );
});

// Get Adoptions
app.get('/adoptions', (req, res) => {
  db.query('SELECT * FROM Adoptions', (err, results) => {
    if (err) return res.status(500).json({ message: err.message });
    res.json(results);
  });
});

// Add Adoption
app.post('/adoptions', (req, res) => {
  const { animalName, adopterName, adoptionDate } = req.body;
  if (!animalName || !adopterName || !adoptionDate) {
    return res.status(400).json({ message: 'Missing required fields' });
  }
  db.query('INSERT INTO Adoptions (animalName, adopterName, adoptionDate) VALUES (?, ?, ?)',
    [animalName, adopterName, adoptionDate],
    err => {
      if (err) return res.status(500).json({ message: err.message });
      res.json({ message: 'Adoption record added' });
    }
  );
});

// Get Medical Records
app.get('/medical', (req, res) => {
  db.query('SELECT * FROM Medical', (err, results) => {
    if (err) return res.status(500).json({ message: err.message });
    res.json(results);
  });
});

// Add Medical Record
app.post('/medical', (req, res) => {
  const { animalName, checkupDate, vetName, diagnosis, treatment } = req.body;
  if (!animalName || !checkupDate || !vetName || !diagnosis || !treatment) {
    return res.status(400).json({ message: 'Missing required fields' });
  }
  db.query('INSERT INTO Medical (animalName, checkupDate, vetName, diagnosis, treatment) VALUES (?, ?, ?, ?, ?)',
    [animalName, checkupDate, vetName, diagnosis, treatment],
    err => {
      if (err) return res.status(500).json({ message: err.message });
      res.json({ message: 'Medical record added' });
    }
  );
});

app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
