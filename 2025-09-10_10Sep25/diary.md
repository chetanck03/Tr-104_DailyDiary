# Daily Diary - September 10, 2025 (Wednesday)

**Training Program:** TR-104 Full Stack Developer Internship  
**Company:** Ascentia Labs  
**Day:** 45

---

## Today's Focus
RESTful API design and implementation

## Tasks Completed
- [ ] Morning standup meeting with the team
- [ ] Reviewed yesterday's code and feedback
- [ ] Worked on restful api design and implementation
- [ ] Implemented practical examples and exercises
- [ ] Code review session with mentor
- [ ] Updated project documentation

## Learning Outcomes
- Gained hands-on experience with restful api design and implementation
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
// RESTful API design patterns
const express = require('express');
const router = express.Router();

// GET /api/v1/products - List all products
router.get('/products', async (req, res) => {
  const { page = 1, limit = 10, sort = 'createdAt' } = req.query;
  
  try {
    const products = await Product.find()
      .limit(limit * 1)
      .skip((page - 1) * limit)
      .sort(sort)
      .exec();
    
    const count = await Product.countDocuments();
    
    res.json({
      products,
      totalPages: Math.ceil(count / limit),
      currentPage: page
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// GET /api/v1/products/:id - Get single product
router.get('/products/:id', async (req, res) => {
  try {
    const product = await Product.findById(req.params.id);
    if (!product) {
      return res.status(404).json({ error: 'Product not found' });
    }
    res.json(product);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// POST /api/v1/products - Create product
router.post('/products', async (req, res) => {
  try {
    const product = new Product(req.body);
    await product.save();
    res.status(201).json(product);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

// PATCH /api/v1/products/:id - Update product
router.patch('/products/:id', async (req, res) => {
  try {
    const product = await Product.findByIdAndUpdate(
      req.params.id,
      req.body,
      { new: true, runValidators: true }
    );
    if (!product) {
      return res.status(404).json({ error: 'Product not found' });
    }
    res.json(product);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

// DELETE /api/v1/products/:id - Delete product
router.delete('/products/:id', async (req, res) => {
  try {
    const product = await Product.findByIdAndDelete(req.params.id);
    if (!product) {
      return res.status(404).json({ error: 'Product not found' });
    }
    res.status(204).send();
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

module.exports = router;
```

**Notes:**
- Implemented RESTful API conventions
- Learned about proper HTTP status codes
- Practiced pagination and filtering
- Used proper error handling patterns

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
