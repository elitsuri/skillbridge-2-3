# skillbridge-2

> SkillBridge 2: Peer-to-peer skill exchange marketplace with video sessions and payments

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway

## 🧰 Tech Stack
PHP, Laravel, MySQL, Redis, Queue

## 🏗️ Architecture
Three-tier architecture: PHP, Laravel backend, native frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/skillbridge-2
cd skillbridge-2

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
