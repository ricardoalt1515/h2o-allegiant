# H2O Allegiant

AI-powered water treatment engineering platform.

## 📁 Project Structure

This is a **multi-repo workspace** with separate Git repositories for frontend and backend.

```
h2o-allegiant/
├── backend/          → Backend API (FastAPI + Python)
│   └── .git/         → Independent Git repo
│
├── frontend/         → Frontend App (Next.js + React)
│   └── .git/         → Independent Git repo
│
└── _docs/            → Shared documentation
```

## 🚀 Quick Start

### Backend (FastAPI)

```bash
cd backend

# Setup environment
cp .env.example .env
# Edit .env and add your OPENAI_API_KEY

# Start with Docker
docker-compose up

# Backend runs at: http://localhost:8000
# API docs: http://localhost:8000/api/v1/docs
```

### Frontend (Next.js)

```bash
cd frontend

# Install dependencies
npm install

# Setup environment
cp .env.example .env.local
# Edit .env.local if needed

# Start development server
npm run dev

# Frontend runs at: http://localhost:3000
```

## 📦 Tech Stack

### Backend
- **Framework**: FastAPI
- **Language**: Python 3.11
- **Database**: PostgreSQL 14
- **Cache**: Redis 6
- **AI**: OpenAI GPT-4o-mini
- **Container**: Docker

### Frontend
- **Framework**: Next.js 15
- **Language**: TypeScript
- **UI**: React 19 + TailwindCSS + shadcn/ui
- **State**: Zustand
- **Forms**: React Hook Form + Zod

## 🌐 Deployment

### Backend
- **Option A**: AWS App Runner (Recommended)
- **Option B**: AWS ECS Fargate

### Frontend
- **Platform**: AWS Amplify Hosting

See `_docs/deployment/` for detailed deployment guides.

## 📚 Documentation

- [Backend README](./backend/README.md)
- [Frontend README](./frontend/README.md)
- [AWS Deployment Guide](./_docs/AWS_DEPLOYMENT_GUIDE.md)
- [Architecture Docs](./_docs/)

## 🔗 Git Repositories

This workspace contains **two independent Git repositories**:

```bash
# Backend repository
cd backend
git remote -v
# Add your backend repo:
# git remote add origin git@github.com:YOUR-USERNAME/h2o-allegiant-backend.git

# Frontend repository
cd frontend
git remote -v
# Add your frontend repo:
# git remote add origin git@github.com:YOUR-USERNAME/h2o-allegiant-frontend.git
```

## 🛠️ Development Workflow

```bash
# Terminal 1: Backend
cd backend
docker-compose up

# Terminal 2: Frontend
cd frontend
npm run dev

# Terminal 3: Git operations
cd backend
git add .
git commit -m "feat: add endpoint"
git push

cd ../frontend
git add .
git commit -m "feat: add component"
git push
```

## 📝 License

Proprietary - All rights reserved

## 👥 Team

H2O Allegiant Engineering Team
