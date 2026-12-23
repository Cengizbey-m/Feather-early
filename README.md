# Feather (the early version)

> **Heads up:** this is where Feather started, back in fall 2025. Our team of four moved to a shared repo after this, and the
> finished app is live at **[feathertrade.org](https://www.feathertrade.org)**. This one stays up as a time capsule.

Feather gives you next-day market insights. A baseline ML model (SVR and random forest) makes the call, and an optional LLM
reads the news for sentiment. The setup notes below are from that first version and may have aged a little.

## Quick Start

### Prerequisites
- Node.js 18+
- Python 3.11+
- Git

### Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

### Frontend Setup
```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

### Docker Setup
```bash
docker-compose up --build
```

## Project Structure

```
feather/
├── frontend/          # React + TypeScript + Vite
├── backend/           # FastAPI + SQLAlchemy
├── docs/              # Documentation
└── .github/workflows/ # CI/CD
```

## API Routes

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/login` | User authentication |
| GET | `/auth/me` | Get current user |
| GET | `/api/tickers/{symbol}/prediction` | Get prediction for symbol |
| GET | `/api/tickers/{symbol}/news` | Get news for symbol |
| GET | `/api/news` | Get global news feed |
| GET | `/api/watchlist` | Get user watchlist |
| POST | `/api/watchlist` | Add symbol to watchlist |
| DELETE | `/api/watchlist/{symbol}` | Remove symbol from watchlist |
| GET | `/api/alerts` | Get user alerts |
| POST | `/api/alerts` | Create new alert |

## Development

### Backend Scripts
- `uvicorn app.main:app --reload` - Start development server
- `pytest` - Run tests
- `ruff check` - Lint code
- `black .` - Format code

### Frontend Scripts
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run test` - Run tests
- `npm run lint` - Lint code

## Documentation

### Core Documentation
- [API Contracts](docs/api-contracts.md) - API specifications and endpoints
- [Architecture](docs/architecture.md) - System architecture and design
- [Runbook](docs/runbook.md) - Operations and troubleshooting guide

### Deployment
- [Quick Deploy Guide](docs/deployment/QUICK_DEPLOY.md) - Fast deployment to Vercel
- [Vercel Deployment](docs/deployment/VERCEL_DEPLOYMENT.md) - Detailed Vercel deployment guide
- [GitHub Setup](docs/deployment/GITHUB_SETUP.md) - Repository setup instructions

### Team Resources
- [Team Onboarding Guide](docs/team/TEAM_ONBOARDING_GUIDE.md) - Complete team guide
- [Team Report](docs/team/TEAM_REPORT.md) - Project overview for team members

### Technical
- [Technical Summary](docs/technical/TECHNICAL_SUMMARY.md) - Technical architecture details

## Contributing

This project uses Conventional Commits. Please follow the format:
- `feat:` for new features
- `fix:` for bug fixes
- `docs:` for documentation changes
- `style:` for formatting changes
- `refactor:` for code refactoring
- `test:` for adding tests
- `chore:` for maintenance tasks

