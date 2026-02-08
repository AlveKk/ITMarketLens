# IT Market Lens

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)](https://github.com/AlveKk/ITMarketLens/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

IT Market Lens is a full-stack application to analyze and compare the global IT job market, calculating Real Purchasing Power (RPP) by combining salaries, local taxes, and cost-of-living data.

## Technical Stack
- Backend: PHP 8.3 + Symfony 7 (REST API)
- Frontend: React + Tailwind CSS
- Database: MySQL 8
- DevOps: Docker, GitLab CI/CD

## Features
- Compare IT job markets across cities
- Filter by job role and seniority
- Calculate net income with local tax and cost-of-living adjustments
- Analyze technology demand

## Getting Started

**Requirements:** Docker, Docker Compose, Node.js, Composer

**Quick Start:**
```bash
git clone https://github.com/AlveKk/ITMarketLens.git
cd ITMarketLens
cp .env.example .env
docker compose up --build
```

Backend: `http://localhost:8000`  
Frontend: `http://localhost:3000`

## Contributing

Fork the repository and submit a pull request. For major changes, open an issue first.

## License

MIT License. See [LICENSE](LICENSE).