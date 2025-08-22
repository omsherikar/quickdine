# 🚀 Quick Start Guide

## ⚡ Get Up and Running in 5 Minutes

### 1. Prerequisites Check
```bash
# Check if you have the required tools
node --version          # Should be 18+
npm --version           # Should be 9+
python --version        # Should be 3.9+
docker --version        # Should be installed
docker-compose --version # Should be installed
```

### 2. Clone and Setup
```bash
# Clone the repository
git clone <your-repo-url>
cd smart-carpool-matcher

# Copy environment file
cp env.example .env

# Edit .env with your configuration
# (You can leave defaults for now)
```

### 3. Start Everything
```bash
# Install all dependencies and start services
npm run setup

# This will:
# ✅ Install root dependencies
# ✅ Install frontend dependencies  
# ✅ Install backend dependencies
# ✅ Start Docker services
# ✅ Set up database
```

### 4. Access Your Services
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:3001
- **ML Service**: http://localhost:8000
- **Database**: localhost:5432
- **Redis**: localhost:6379

### 5. Start Developing
```bash
# Start all services in development mode
npm run dev

# Or start individual services
npm run dev:frontend    # Frontend development
npm run dev:backend     # Backend development
npm run dev:ml          # ML service development
```

## 🛠️ Common Commands

### Development
```bash
npm run dev             # Start all services
npm run dev:frontend    # Start frontend only
npm run dev:backend     # Start backend only
npm run dev:ml          # Start ML service only
```

### Docker Management
```bash
npm run docker:up       # Start all containers
npm run docker:down     # Stop all containers
npm run docker:build    # Rebuild containers
```

### Testing
```bash
npm test                # Run all tests
npm run test:frontend   # Frontend tests
npm run test:backend    # Backend tests
npm run test:ml         # ML service tests
```

### Code Quality
```bash
npm run lint            # Check code quality
npm run lint:fix        # Fix code quality issues
npm run format          # Format code
```

## 📁 Project Structure Quick Reference

```
smart-carpool-matcher/
├── frontend/           # React.js frontend app
├── backend/            # Node.js API server
├── ml-service/         # Python ML service
├── docs/               # Project documentation
├── deployment/         # Docker & deployment configs
├── tests/              # Test suites
└── tools/              # Development utilities
```

## 👥 **Your Team Structure**

### 🎨 **Frontend Team**
- **Abhinav Srivastava** - Tech Co-Lead (Frontend)
- **Swayam Jaiswal** - UI/UX Designer & Frontend Support

### 🔧 **Backend Team**
- **Ayush Srivastava** - Tech Co-Lead (Backend)

### 📚 **Documentation & Research Team**
- **Shivanya Jaiswal** - Documentation & Research Lead / Co-Presenter
- **Shivalika Tiwari** - Lead Presenter & Documentation

### 🚀 **Project Management**
- **Om Sherikar** - Team Leader & Integration Coordinator

## 🔧 Troubleshooting

### Common Issues

#### Port Already in Use
```bash
# Check what's using the port
lsof -i :3000
lsof -i :3001
lsof -i :8000

# Kill the process
kill -9 <PID>
```

#### Docker Issues
```bash
# Reset Docker containers
npm run docker:down
docker system prune -f
npm run docker:up
```

#### Database Connection Issues
```bash
# Check if PostgreSQL is running
docker ps | grep postgres

# Restart database
docker restart carpool_postgres
```

#### Dependencies Issues
```bash
# Clean install
rm -rf node_modules package-lock.json
npm install
```

## 📱 Team Communication

### Daily Standup
- **Time**: 9:00 AM
- **Duration**: 15 minutes
- **Format**: What I did, What I'm doing, Blockers

### Communication Channels
- **Slack/Discord**: #general, #frontend, #backend, #design, #documentation, #coordination
- **GitHub**: Issues, Pull Requests, Projects
- **Notion**: Project documentation and planning

### Team-Specific Channels
- **#frontend** - Abhinav, Swayam
- **#backend** - Ayush
- **#design** - Swayam, Shivalika
- **#documentation** - Shivanya, Shivalika
- **#coordination** - Om

## 🎯 Next Steps

### 1. **Read the Documentation**
   - [Team Setup Guide](docs/TEAM_SETUP.md) - Detailed team roles and workflows
   - [Project Roadmap](docs/PROJECT_ROADMAP.md) - Development phases and timelines
   - [Project Summary](PROJECT_SUMMARY.md) - Complete project overview

### 2. **Set Up Your Development Environment**
   - Configure your IDE (VS Code recommended)
   - Install recommended extensions
   - Set up Git hooks

### 3. **Join Team Channels**
   - Join Slack/Discord channels
   - Follow GitHub repository
   - Set up Notion access

### 4. **Start with Your Role**
   - **Frontend Team**: Start with React components and UI
   - **Backend Team**: Begin with API endpoints and database
   - **Documentation Team**: Set up Notion and start research
   - **Project Management**: Coordinate team setup and planning

## 🆘 Need Help?

### Role-Based Support
- **Frontend Issues**: Ask Abhinav or Swayam in #frontend
- **Backend Issues**: Ask Ayush in #backend
- **Design Questions**: Ask Swayam or Shivalika in #design
- **Documentation Help**: Ask Shivanya or Shivalika in #documentation
- **Project Coordination**: Ask Om in #coordination

### General Support
- **Technical Issues**: Ask in relevant team channels
- **Process Questions**: Check documentation first
- **Urgent Issues**: @mention Om (Team Leader)
- **Feature Requests**: Create GitHub issues

## 🎯 Team-Specific Quick Start

### 🎨 **Frontend Team (Abhinav + Swayam)**
```bash
cd frontend
npm install
npm start
# Focus on: components/, pages/, store/
```

### 🔧 **Backend Team (Ayush)**
```bash
cd backend
npm install
npm run dev
# Focus on: controllers/, models/, routes/
```

### 📚 **Documentation Team (Shivanya + Shivalika)**
```bash
# Set up Notion workspace
# Review docs/ folder structure
# Start with: docs/api/, docs/design/
```

### 🚀 **Project Management (Om)**
```bash
# Review deployment/ and tools/ folders
# Set up project management tools
# Coordinate team setup
```

---

**Welcome to the team! 🎉 Let's build something amazing together! 🚗💚**
