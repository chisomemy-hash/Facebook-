# Setup & Installation Guide

Complete guide for setting up and running the Facebook Fintech platform locally.

## 📋 Prerequisites

### System Requirements
- **OS**: Linux, macOS, or Windows (with WSL2)
- **RAM**: 8GB minimum (16GB recommended)
- **Disk Space**: 20GB minimum

### Required Software
- **Git** (2.30+)
- **Docker** & **Docker Compose** (20.10+)
- **Node.js** (16+ LTS recommended)
- **npm** (8+) or **yarn** (1.22+)
- **Flutter SDK** (3.10+)
- **Xcode** (macOS only, for iOS development)
- **Android Studio** (for Android development)

## 🚀 Quick Start with Docker Compose

The fastest way to get started is using Docker Compose:

```bash
# Clone the repository
git clone https://github.com/chisomemy-hash/Facebook-.git
cd Facebook-

# Start all services
docker-compose up -d

# Check service status
docker-compose ps

# View logs
docker-compose logs -f
```

Services will be available at:
- **Backend API**: http://localhost:3000
- **Web Application**: http://localhost:3001
- **Database Admin (PgAdmin)**: http://localhost:5050
- **Redis**: localhost:6379

### Stopping Services

```bash
# Stop all services
docker-compose down

# Stop and remove volumes (WARNING: loses data)
docker-compose down -v
```

## 🔧 Manual Setup (Without Docker)

### 1. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Install dependencies
npm install

# Create environment file
cp .env.example .env

# Edit .env with your configuration
nano .env

# Run database migrations
npm run migrate

# (Optional) Seed database
npm run seed

# Start development server
npm run dev
```

Backend will be available at: http://localhost:3000

### 2. Frontend Web Setup

```bash
# Navigate to web directory
cd web

# Install dependencies
npm install

# Create environment file
cp .env.example .env

# Edit .env with your configuration
nano .env

# Start development server
npm run dev
```

Web app will be available at: http://localhost:5173

### 3. Mobile App Setup

```bash
# Navigate to mobile directory
cd mobile

# Get Flutter dependencies
flutter pub get

# Run on connected device or emulator
flutter run

# Or run on web
flutter run -d chrome
```

## 🗄️ Database Setup

### PostgreSQL (without Docker)

```bash
# Install PostgreSQL (macOS with Homebrew)
brew install postgresql

# Start PostgreSQL service
brew services start postgresql

# Create database user
createuser -P fintech_user

# Create database
createdb -U fintech_user fintech_db

# Run migrations
cd backend && npm run migrate
```

### Database Connection

Update `.env` in backend:
```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=fintech_user
DB_PASSWORD=your_secure_password
DB_NAME=fintech_db
```

## 📦 Environment Configuration

### Backend (.env)

```env
# Required Settings
NODE_ENV=development
PORT=3000
DB_HOST=localhost
DB_PORT=5432
DB_USER=fintech_user
DB_PASSWORD=fintech_password
DB_NAME=fintech_db

# JWT
JWT_SECRET=your_super_secret_key
JWT_EXPIRES_IN=7d

# Redis
REDIS_URL=redis://localhost:6379

# Optional API Keys (get from respective services)
STRIPE_API_KEY=your_key
PAYSTACK_API_KEY=your_key
```

### Web (.env)

```env
VITE_API_URL=http://localhost:3000
VITE_ENVIRONMENT=development
VITE_ENABLE_LOGGING=true
```

### Mobile (.env)

```env
API_URL=http://localhost:3000
ENABLE_LOGGING=true
BUILD_FLAVOR=development
```

## 🧪 Testing Setup

### Backend Tests

```bash
cd backend
npm test
```

### Web Tests

```bash
cd web
npm test
```

### Mobile Tests

```bash
cd mobile
flutter test
```

## 🔗 Connecting Services

### Verify Backend is Running

```bash
# Check if backend API is responding
curl http://localhost:3000/health

# Should return:
# {"status":"ok","timestamp":"2026-05-05T10:00:00Z"}
```

### Verify Database Connection

```bash
# From backend directory
npm run db:status

# Or manually
psql -h localhost -U fintech_user -d fintech_db -c "SELECT version();"
```

### Verify Redis Connection

```bash
redis-cli ping

# Should return: PONG
```

## 📝 Git Workflow Setup

### Clone and Branch

```bash
# Clone repository
git clone https://github.com/chisomemy-hash/Facebook-.git
cd Facebook-

# Create feature branch from develop
git checkout -b feature/your-feature-name develop

# Make your changes
git add .
git commit -m "feat(module): description of changes"

# Push to GitHub
git push origin feature/your-feature-name
```

### Branching Strategy

- `main` - Production-ready code
- `develop` - Integration/staging branch
- `feature/*` - New features
- `bugfix/*` - Bug fixes
- `hotfix/*` - Production hotfixes

## 🐳 Docker Troubleshooting

### Container Won't Start

```bash
# Check logs
docker-compose logs backend

# Rebuild images
docker-compose build --no-cache

# Start services again
docker-compose up -d
```

### Database Connection Issues

```bash
# Check if postgres container is running
docker-compose ps postgres

# Reset database
docker-compose exec postgres dropdb -U fintech_user fintech_db
docker-compose exec postgres createdb -U fintech_user fintech_db
docker-compose exec backend npm run migrate
```

### Port Already in Use

```bash
# Find process using port (e.g., 3000)
lsof -i :3000

# Kill process
kill -9 <PID>

# Or change port in docker-compose.yml
```

## ✅ Verification Checklist

After setup, verify everything is working:

- [ ] Backend API running at http://localhost:3000
- [ ] Web app running at http://localhost:3001 (or http://localhost:5173)
- [ ] Database connected and migrations run
- [ ] Redis connection working
- [ ] Can register new user
- [ ] Can login successfully
- [ ] All tests passing

## 📚 Next Steps

1. **Review Documentation**: Read [API.md](./API.md) for API endpoints
2. **Understand Architecture**: Check [ARCHITECTURE.md](./ARCHITECTURE.md)
3. **Database Design**: Study [DATABASE.md](./DATABASE.md)
4. **Start Development**: Create a feature branch and begin coding
5. **Review Security**: Read [SECURITY.md](./SECURITY.md)

## 🆘 Getting Help

- Check existing issues: https://github.com/chisomemy-hash/Facebook-/issues
- Read error messages carefully - they usually indicate the problem
- Check service logs: `docker-compose logs -f service_name`
- Ask in discussions or create an issue

## 📖 Useful Commands

```bash
# View all services status
docker-compose ps

# View service logs
docker-compose logs backend
docker-compose logs -f backend  # Follow logs

# Access database
docker-compose exec postgres psql -U fintech_user -d fintech_db

# Run backend commands inside container
docker-compose exec backend npm run migrate

# Rebuild a specific service
docker-compose build backend

# Remove all containers and volumes
docker-compose down -v
```

---

**Last Updated**: 2026-05-05
