# Full Stack Dealership Review Platform

A full-stack cloud-native web application developed for the **IBM Full Stack Software Developer Capstone**. The platform enables customers across the United States to browse national car dealerships, filter locations by state, inspect dealer-specific customer reviews enhanced with real-time AI sentiment analysis, and submit new dealership reviews.

---

## System Architecture

The application follows a decoupled, multi-service architecture where a Django backend acts as both the web host and a proxy layer connecting the React frontend to external microservices:

1. **Client & Web Layer (React + Django):**
   * Static pages (**Home**, **About Us**, **Contact Us**) are served via Django templates.
   * Dynamic single-page views (**Login**, **Register**, **Dealers Directory**, **Dealer Details**, and **Post Review**) are built in **React** and served through Django routes.
   * **SQLite** stores Django user accounts, session authentication, and relational vehicle inventory (`CarMake` and `CarModel`).
2. **Dealership & Review Data Service (Node.js + Express + MongoDB):**
   * A containerized **Express.js** REST API backed by **MongoDB** manages dealership records and customer reviews (`/fetchDealers`, `/fetchDealers/:state`, `/fetchDealer/:id`, `/fetchReviews/dealer/:id`, and `/insert_review`).
3. **Sentiment Analysis Microservice (Python + IBM Code Engine):**
   * A serverless microservice deployed on **IBM Cloud Code Engine** analyzes customer review text via `/analyze/<text>` and returns `positive`, `neutral`, or `negative` sentiment classifications, which the UI renders as visual sentiment icons.
4. **CI/CD & Container Orchestration (GitHub Actions + Docker + Kubernetes):**
   * **GitHub Actions** automatically runs **Flake8** (Python) and **JSHint** (JavaScript) code quality checks on every push and pull request to `main`.
   * The full application is packaged with **Docker** and deployed on **Kubernetes** using `deployment.yaml` and `entrypoint.sh`.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, JavaScript (ES6+), HTML5, CSS3, Bootstrap |
| **Backend & Proxy** | Python, Django, Django ORM, Gunicorn |
| **Database & API** | Node.js, Express.js, MongoDB, Mongoose, SQLite |
| **Cloud & AI Services** | IBM Cloud Code Engine (Sentiment Analyzer Microservice), IBM Container Registry |
| **DevOps & CI/CD** | Docker, Kubernetes, GitHub Actions (`flake8`, `jshint`) |

---

## Core Features

* **User Management:** Full registration, login, and logout workflow backed by Django authentication and React state management.
* **Dealership Directory & Filtering:** Browse all dealerships nationwide or filter dealerships dynamically by state.
* **Dealer Profiles & AI Sentiment Icons:** View address/location details alongside customer reviews tagged with positive, neutral, or negative sentiment indicators.
* **Authenticated Review Submission:** Logged-in users can post reviews specifying purchase status, purchase date, car make, car model, and model year.
* **Django Admin Inventory Panel:** Administrative interface for managing `CarMake` and `CarModel` records.

---

## Project Structure

```text
xrwvm-fullstack_developer_capstone/
├── .github/
│   └── workflows/
│       └── main.yml                 # Automated Flake8 & JSHint CI/CD workflow
└── server/
    ├── Dockerfile                   # Container build configuration for Django + React
    ├── deployment.yaml              # Kubernetes deployment manifest
    ├── entrypoint.sh                # Startup script for migrations and static files
    ├── requirements.txt             # Python dependencies
    ├── database/                    # Express.js + MongoDB backend microservice
    │   ├── app.js                   # REST endpoints for dealerships and reviews
    │   ├── dealership.js            # Mongoose schema for dealerships
    │   ├── review.js                # Mongoose schema for reviews
    │   └── inventory.js             # Mongoose schema for car inventory
    ├── djangoapp/                   # Core Django application & proxy views
    │   ├── models.py                # CarMake and CarModel relational models
    │   ├── admin.py                 # Admin panel registrations
    │   ├── views.py                 # Auth, car catalog, and proxy API endpoints
    │   ├── urls.py                  # App URL routing
    │   └── restapis.py              # HTTP client for Express API & Sentiment Analyzer
    ├── djangoproj/                  # Django project settings and root URLs
    └── frontend/                    # React single-page application
        └── src/
            └── components/          # Login, Register, Dealers, Dealer, PostReview
```

---

## Local Setup & Execution

### 1. Start the Express-MongoDB Dealership API
```bash
cd server/database
docker build . -t nodeapp
docker-compose up -d
```

### 2. Configure Environment Variables
Create `server/djangoapp/.env` with your Express backend URL and IBM Code Engine Sentiment Analyzer URL:
```env
backend_url=<your-express-api-url>
sentiment_analyzer_url=<your-code-engine-sentiment-url>/
```

### 3. Build the React Frontend
```bash
cd server/frontend
npm install
npm run build
```

### 4. Run the Django Server
```bash
cd server
python3 -m venv djangoenv
source djangoenv/bin/activate
pip install -r requirements.txt
python3 manage.py makemigrations
python3 manage.py migrate
python3 manage.py runserver
```

### 5. Deploy to Kubernetes
```bash
cd server
docker build -t us.icr.io/<your-namespace>/dealership .
docker push us.icr.io/<your-namespace>/dealership
kubectl apply -f deployment.yaml
kubectl port-forward deployment.apps/dealership 8000:8000
```
