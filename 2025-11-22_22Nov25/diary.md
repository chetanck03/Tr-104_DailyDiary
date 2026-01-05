# Daily Diary - November 22, 2025 (Saturday)

**Training Program:** TR-104 Full Stack Developer Internship  
**Company:** Ascentia Labs  
**Day:** 108

---

## Today's Focus
Authentication and authorization (JWT, OAuth)

## Tasks Completed
- [ ] Morning standup meeting with the team
- [ ] Reviewed yesterday's code and feedback
- [ ] Worked on authentication and authorization (jwt, oauth)
- [ ] Implemented practical examples and exercises
- [ ] Code review session with mentor
- [ ] Updated project documentation

## Learning Outcomes
- Gained hands-on experience with authentication and authorization (jwt, oauth)
- Understood best practices and common patterns
- Learned debugging techniques for related issues
- Explored real-world use cases

## Challenges Faced
- Understanding complex concepts initially
- Debugging implementation issues
- Integrating with existing codebase

## Solutions Applied
- Researched documentation and tutorials
- Discussed with team members and mentor
- Practiced with small code examples
- Reviewed similar implementations

## Code Snippets / Notes
```javascript
// Security best practices implementation

// 1. Input validation and sanitization
const validator = require('validator');

function sanitizeInput(input) {
  return validator.escape(input.trim());
}

// 2. Password hashing with bcrypt
const bcrypt = require('bcrypt');
const SALT_ROUNDS = 12;

async function hashPassword(password) {
  return await bcrypt.hash(password, SALT_ROUNDS);
}

async function verifyPassword(password, hash) {
  return await bcrypt.compare(password, hash);
}

// 3. JWT token generation
const jwt = require('jsonwebtoken');

function generateToken(userId) {
  return jwt.sign(
    { userId },
    process.env.JWT_SECRET,
    { expiresIn: '1h' }
  );
}

// 4. Rate limiting
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // limit each IP to 100 requests per windowMs
  message: 'Too many requests from this IP'
});

app.use('/api/', limiter);

// 5. CORS configuration
const cors = require('cors');

app.use(cors({
  origin: process.env.ALLOWED_ORIGINS.split(','),
  credentials: true,
  optionsSuccessStatus: 200
}));

// 6. Helmet for security headers
const helmet = require('helmet');
app.use(helmet());

// 7. SQL injection prevention
const query = 'SELECT * FROM users WHERE id = ?';
db.execute(query, [userId]); // Use parameterized queries
```

**Security Checklist:**
- [x] Implement input validation
- [x] Use parameterized queries
- [x] Enable HTTPS only
- [x] Set security headers
- [x] Implement rate limiting
- [x] Use strong password hashing
- [x] Validate JWT tokens
- [x] Sanitize user input

**Notes:**
- Learned about OWASP Top 10 vulnerabilities
- Practiced secure coding patterns
- Implemented authentication best practices
- Used security middleware (helmet, cors)

## Resources Used
- Official documentation
- Team knowledge base
- Online tutorials and courses
- Stack Overflow discussions

## Tomorrow's Plan
- Continue building on today's learning
- Start new module or deepen current topic
- Work on assigned project tasks
- Participate in code review sessions

## Mentor Feedback
_Notes from mentor review session_

---

**Hours Logged:** 8 hours  
**Status:** ✅ Completed
