# Daily Diary - September 11, 2025 (Thursday)

**Training Program:** TR-104 Full Stack Developer Internship  
**Company:** Ascentia Labs  
**Day:** 46

---

## Today's Focus
MongoDB database operations and schema design

## Tasks Completed
- [ ] Morning standup meeting with the team
- [ ] Reviewed yesterday's code and feedback
- [ ] Worked on mongodb database operations and schema design
- [ ] Implemented practical examples and exercises
- [ ] Code review session with mentor
- [ ] Updated project documentation

## Learning Outcomes
- Gained hands-on experience with mongodb database operations and schema design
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
```sql
-- Complex JOIN query with aggregation
SELECT 
  u.id,
  u.name,
  u.email,
  COUNT(o.id) as total_orders,
  SUM(o.total_amount) as total_spent,
  AVG(o.total_amount) as avg_order_value
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.created_at >= DATE_SUB(NOW(), INTERVAL 6 MONTH)
GROUP BY u.id, u.name, u.email
HAVING COUNT(o.id) > 0
ORDER BY total_spent DESC
LIMIT 10;

-- Create index for performance
CREATE INDEX idx_orders_user_created 
ON orders(user_id, created_at);

-- Transaction example
START TRANSACTION;

UPDATE accounts 
SET balance = balance - 100 
WHERE user_id = 1;

UPDATE accounts 
SET balance = balance + 100 
WHERE user_id = 2;

COMMIT;
```

**Notes:**
- Practiced complex JOIN operations
- Learned about query optimization with indexes
- Understood ACID properties and transactions
- Used aggregate functions (COUNT, SUM, AVG)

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
