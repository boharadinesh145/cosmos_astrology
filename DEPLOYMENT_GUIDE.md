# Astrology Consultation Platform - Complete Setup Guide

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      Client Applications                         │
├──────────────────────────────────────────────────────────────────┤
│  Tkinter Desktop Client  │  Web Dashboard (HTML/JS)  │  Mobile   │
│  (astrology_client_v2.py) │  (frontend/dashboard/)   │  (Optional)│
└───────────────┬──────────────────────────────┬────────────────────┘
                │ HTTP/WebSocket                │ HTTP/WebSocket
                │                               │
┌───────────────▼───────────────────────────────▼────────────────┐
│                  FastAPI Backend (Port 8000)                   │
├────────────────────────────────────────────────────────────────┤
│  • Authentication & JWT                                        │
│  • Question Queue Management                                   │
│  • Real-time WebSocket Chat                                    │
│  • Payment Processing Integration                              │
│  • Notification System                                         │
│  • Astrologer Assignment Logic                                 │
└───────────────┬────────────────────────────────┬────────────────┘
                │ SQL                            │ SQL
                │                                │
    ┌───────────▼──────────────┐    ┌──────────▼─────────────┐
    │  PostgreSQL Database     │    │  SQLite (Dev)          │
    │  ──────────────────      │    │  ──────────────        │
    │  • users                 │    │  • users               │
    │  • questions             │    │  • questions           │
    │  • messages              │    │  • messages            │
    │  • consultations         │    │  • consultations       │
    │  • ratings               │    │  • ratings             │
    │  • notifications         │    │  • notifications       │
    └────────────────────────────┘    └────────────────────────┘
                │                                │
    External Services:                          │
    • SMTP Server (Email)                       │
    • Khalti (Payment)                          │
    • eSewa (Payment)                           │
    • PayPal (Payment)                          │
    • Stripe (Payment)                          │
```

## Installation Steps

### Prerequisites

- Python 3.9+
- PostgreSQL (for production) or SQLite (for development)
- Docker & Docker Compose (optional, for containerized deployment)
- Git
- Node.js (optional, for frontend enhancements)

### Step 1: Clone Repository & Setup

```bash
cd c:\Users\dines\OneDrive\Desktop\Kundali
git clone <repository-url> .
```

### Step 2: Create Virtual Environment

```bash
# Windows PowerShell
python -m venv venv
.\venv\Scripts\Activate.ps1

# Or with conda
conda create -n astrology python=3.10
conda activate astrology
```

### Step 3: Install Dependencies

```bash
# Backend dependencies
pip install -r requirements_backend.txt

# Frontend dependencies (if using Node)
cd frontend/dashboard
npm install
```

### Step 4: Create .env File

Create `.env` in the project root:

```env
# Database
DATABASE_URL=sqlite:///./astrology_consultation.db
# Or for PostgreSQL:
# DATABASE_URL=postgresql://user:password@localhost:5432/astrology_db

# Security
SECRET_KEY=your-super-secret-key-change-this-in-production-12345

# Email Configuration (Gmail Example)
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=your-app-specific-password

# Payment Gateways
# Khalti (Nepal)
KHALTI_PUBLIC_KEY=test_public_key_
KHALTI_SECRET_KEY=test_secret_key_

# eSewa (Nepal)
ESEWA_MERCHANT_CODE=EPAYTEST

# PayPal (US/International)
PAYPAL_CLIENT_ID=your_paypal_client_id
PAYPAL_SECRET=your_paypal_secret
PAYPAL_MODE=sandbox  # or live

# Stripe (US/International)
STRIPE_SECRET_KEY=sk_test_your_stripe_key
STRIPE_PUBLISHABLE_KEY=pk_test_your_publishable_key

# Application Settings
ENVIRONMENT=development  # or production
ALLOW_REGISTRATION=true
MAX_QUESTIONS_PER_USER=10
DEFAULT_CONSULTATION_DURATION=30  # minutes
DEFAULT_CONSULTATION_RATE=50  # USD/hour
```

### Step 5: Initialize Database

```bash
cd backend

# For development (SQLite)
python -c "from database import init_db; init_db()"

# For production (PostgreSQL with migrations)
alembic upgrade head
```

### Step 6: Run Backend Server

```bash
# Development with auto-reload
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000

# Or with Gunicorn (production)
gunicorn -w 4 -k uvicorn.workers.UvicornWorker backend.main:app --bind 0.0.0.0:8000
```

### Step 7: Run Frontend Client

```bash
# Terminal 1: Backend is running (from step 6)

# Terminal 2: Run Tkinter client
cd marriage
python astrology_client_v2.py

# Or run web dashboard
# Open browser to http://localhost:8000/frontend/dashboard/index.html
```

## Docker Deployment

### Using Docker Compose (Recommended)

```bash
# Build and start all services
docker-compose up -d

# Check logs
docker-compose logs -f backend

# Stop services
docker-compose down

# Access:
# - API Docs: http://localhost:8000/docs
# - Database: localhost:5432
# - Frontend: http://localhost/dashboard/
```

### Manual Docker Build

```bash
# Build image
docker build -t astrology-backend:1.0 -f backend/Dockerfile .

# Run container
docker run -p 8000:8000 \
  -e DATABASE_URL=sqlite:///./astrology.db \
  -e SECRET_KEY=your-secret \
  astrology-backend:1.0
```

## Database Migrations (PostgreSQL)

```bash
# Create new migration
alembic revision --autogenerate -m "Add new column"

# Apply migrations
alembic upgrade head

# Rollback
alembic downgrade -1
```

## Payment Gateway Setup

### Khalti (Nepal)

1. Register at https://khalti.com/developers
2. Create test merchant
3. Get Public & Secret Keys
4. Add to .env file
5. Test with amount in paisa (1 NPR = 100 paisa)

```
Test Amount: 30000 paisa = 300 NPR
```

### eSewa (Nepal)

1. Register at https://esewa.com.np
2. Use EPAYTEST merchant code for testing
3. Test amount: 100 (rupees)
4. No credentials needed for test mode

### PayPal

1. Create account at https://developer.paypal.com
2. Create Sandbox application
3. Get Client ID & Secret
4. Use Sandbox mode (mode=sandbox) in .env
5. Test amount: $10.00

### Stripe

1. Create account at https://stripe.com
2. Get API Keys from Dashboard
3. Use Test Keys (sk_test_...)
4. Test card: 4242 4242 4242 4242

## Testing

### API Testing with curl

```bash
# Register user
curl -X POST http://localhost:8000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "email": "test@example.com",
    "full_name": "Test User",
    "password": "password123"
  }'

# Login
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "password": "password123"
  }'

# Create question (use token from login)
curl -X POST http://localhost:8000/api/questions \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "category": "Marriage",
    "title": "When will I marry?",
    "description": "I want to know about my marriage timeline",
    "is_public": true
  }'

# Health check
curl http://localhost:8000/health
```

### Using Swagger/OpenAPI

1. Start backend server
2. Visit http://localhost:8000/docs
3. Try endpoints interactively
4. Authentication required for protected endpoints

## Production Deployment

### On Linux Server (Ubuntu 20.04+)

```bash
# 1. Update system
sudo apt-get update && sudo apt-get upgrade -y

# 2. Install dependencies
sudo apt-get install -y python3.10 python3.10-venv \
  postgresql postgresql-contrib \
  nginx \
  supervisor \
  certbot python3-certbot-nginx

# 3. Clone and setup
git clone <repo> /opt/astrology
cd /opt/astrology
python3.10 -m venv venv
source venv/bin/activate
pip install -r requirements_backend.txt

# 4. Setup PostgreSQL
sudo -u postgres createdb astrology_db
sudo -u postgres createuser astrology_user
# Set password: ALTER USER astrology_user WITH PASSWORD 'secure_password';

# 5. Configure Nginx
sudo cp nginx.conf /etc/nginx/sites-available/astrology
sudo ln -s /etc/nginx/sites-available/astrology /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx

# 6. Setup Supervisor for auto-restart
sudo cp supervisor.conf /etc/supervisor/conf.d/astrology.conf
sudo supervisorctl reread
sudo supervisorctl update

# 7. SSL Certificate
sudo certbot certonly --nginx -d yourdomain.com

# 8. Start application
sudo supervisorctl start astrology
```

### Environment Variables in Production

```bash
# Use .env file or environment variables
export DATABASE_URL=postgresql://user:pass@localhost/db
export SECRET_KEY=very-long-random-string
export ENVIRONMENT=production
export EMAIL_USER=noreply@yourdomain.com
export EMAIL_PASSWORD=your-app-password

# Start with Gunicorn
gunicorn -w 4 -b 0.0.0.0:8000 backend.main:app
```

### SSL/HTTPS

```bash
# Let's Encrypt with Certbot
sudo certbot renew --dry-run

# Auto-renew with cron
echo "0 12 * * * /usr/bin/certbot renew --quiet" | sudo crontab -
```

## Monitoring & Logging

### Application Logs

```bash
# Docker
docker-compose logs -f backend --tail=100

# Supervisor
sudo tail -f /var/log/supervisor/astrology.log

# Systemd
sudo journalctl -u gunicorn_astrology -f
```

### Database Monitoring

```bash
# PostgreSQL
psql -U astrology_user -d astrology_db

# Check active connections
SELECT * FROM pg_stat_activity;

# View slow queries
SELECT query_start, query FROM pg_stat_statements;
```

## Troubleshooting

### WebSocket Connection Issues

```python
# Check WebSocket connectivity
# Browser DevTools > Network > WS filter
# Should see: ws://localhost:8000/ws/questions/1/user_id
```

### Database Connection Errors

```bash
# Test connection
python -c "from database import engine; print(engine.connect())"

# Check PostgreSQL service
sudo systemctl status postgresql

# Reset database
# Delete astrology_consultation.db or DROP DATABASE astrology_db;
```

### Payment Gateway Issues

```python
# Test payment processors
python -c "from backend.payments import payment_processor; print(payment_processor.process_khalti_payment(100, 1))"
```

### Email Notification Issues

```python
# Test SMTP
import smtplib
server = smtplib.SMTP('smtp.gmail.com', 587)
server.starttls()
server.login(email, password)
```

## Performance Optimization

### Caching

```python
# Redis for session management (optional)
from fastapi_cache2 import FastAPICache2

# Configure Redis
FastAPICache2.init(RedisBackend(redis_client), prefix="fastapi-cache")
```

### Database Indexing

```sql
-- Add indexes for frequently queried fields
CREATE INDEX idx_questions_status ON questions(status);
CREATE INDEX idx_questions_user_id ON questions(user_id);
CREATE INDEX idx_messages_question_id ON messages(question_id);
CREATE INDEX idx_users_role ON users(role);
```

### Load Balancing

```bash
# Nginx upstream
upstream astrology_backend {
    server localhost:8000;
    server localhost:8001;
    server localhost:8002;
}
```

## Security Checklist

- [ ] Change SECRET_KEY in production
- [ ] Use HTTPS only
- [ ] Set secure CORS origins
- [ ] Use strong database passwords
- [ ] Enable rate limiting
- [ ] Setup authentication for all API routes
- [ ] Validate all user inputs
- [ ] Use environment variables for secrets
- [ ] Regular security updates
- [ ] Backup database regularly
- [ ] Monitor suspicious activities
- [ ] Use VPN for admin access

## Backup & Recovery

```bash
# PostgreSQL backup
pg_dump astrology_db > backup_$(date +%Y%m%d).sql

# Restore
psql astrology_db < backup_20240107.sql

# Automated daily backup
0 2 * * * /usr/bin/pg_dump astrology_db | gzip > /backups/astrology_$(date +\%Y\%m\%d).sql.gz
```

## Support & Contact

- Email: support@cosmosastrology.com
- Documentation: https://docs.cosmosastrology.com
- Issues: https://github.com/cosmosastrology/issues

## License

Proprietary Software - Cosmos Astrology Platform
