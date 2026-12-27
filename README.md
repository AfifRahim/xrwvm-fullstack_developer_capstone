# fullstack_developer_capstone

**Repository:** `xrwvm-fullstack_developer_capstone`

**Project name:** Best Cars Dealership – Full Stack Car Dealership Review Application

A national car retailer ("Best Cars") lets customers browse its dealerships across the US, filter them by state, read reviews with sentiment analysis, and post their own reviews after signing up.

## Architecture

| Component | Technology | Purpose |
|---|---|---|
| Web app / proxy services | Django | User auth (login, logout, register), car makes and models, proxies to backend APIs |
| Front end | React (built and served by Django) | Login, Register, Dealers list, Dealer details, Post Review pages |
| Static pages | HTML + Bootstrap | Home, About Us, Contact Us |
| Dealers & reviews API | Node.js / Express + MongoDB | `/fetchDealers`, `/fetchDealers/:state`, `/fetchDealer/:id`, `/fetchReviews/dealer/:id`, `/insert_review` |
| Sentiment analyzer | Flask + NLTK VADER (IBM Code Engine) | `/analyze/<text>` returns positive / neutral / negative |
| CI | GitHub Actions | flake8 for Python, JSHint for JavaScript |
| Deployment | Docker + Kubernetes | `server/Dockerfile`, `server/deployment.yaml` |

## Running locally

```bash
# Dealers & reviews API (needs MongoDB)
cd server/database && docker build . -t nodeapp && docker-compose up

# Front end
cd server/frontend && npm install && npm run build

# Django
cd server && pip install -r requirements.txt
python manage.py makemigrations && python manage.py migrate
python manage.py runserver
```
