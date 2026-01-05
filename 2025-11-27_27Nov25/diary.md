# Daily Diary - November 27, 2025 (Thursday)

**Training Program:** TR-104 Full Stack Developer Internship  
**Company:** Ascentia Labs  
**Day:** 112

---

## Today's Focus
Docker containerization basics

## Tasks Completed
- [ ] Morning standup meeting with the team
- [ ] Reviewed yesterday's code and feedback
- [ ] Worked on docker containerization basics
- [ ] Implemented practical examples and exercises
- [ ] Code review session with mentor
- [ ] Updated project documentation

## Learning Outcomes
- Gained hands-on experience with docker containerization basics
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
```dockerfile
# Multi-stage Dockerfile for Node.js app
FROM node:18-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy source code
COPY . .

# Build application
RUN npm run build

# Production stage
FROM node:18-alpine

WORKDIR /app

# Copy built assets from builder
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package*.json ./

# Create non-root user
RUN addgroup -g 1001 -S nodejs &&     adduser -S nodejs -u 1001

USER nodejs

EXPOSE 3000

CMD ["node", "dist/server.js"]
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DB_HOST=db
    depends_on:
      - db
    networks:
      - app-network

  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=myapp
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=password
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - app-network

volumes:
  postgres-data:

networks:
  app-network:
    driver: bridge
```

**Notes:**
- Learned multi-stage builds for smaller images
- Practiced Docker Compose for multi-container apps
- Implemented security best practices (non-root user)
- Used volumes for data persistence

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
