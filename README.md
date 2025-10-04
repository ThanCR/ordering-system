# Orders API

API that can be used to manage a small business orders
The main objective is to simulate a real working environment as a software developer using Github, issues, PRs and CI/CD

## Tech Stack
- Node.js + Express
- PostgreSQL
- Jest (tests)
- GitHub Actions (CI)

## Folder Structure
- `src/routes`: endpoint definition (ej. `/orders`, `/customers`)
- `src/controllers`: business logic
- `src/models`: data schemas
- `src/db`: database configuration
- `tests/`: unit test
- `docs/`: project documentation

## How to start
```bash
git clone https://github.com/myuser/orders-api.git
cd orders-api
npm install
npm run dev
