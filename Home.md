# 🌿 4BetterLife — Documentation Wiki

Welcome to the official documentation for **4BetterLife**, a personal wellness and habit-tracking platform designed with a clean, production-ready cloud architecture.

---

## 🏗️ Architecture Overview

The backend runs containerized on **AWS EC2 (`eu-west-3`)**, behind a **Caddy** reverse proxy handling automatic HTTPS (Let's Encrypt). Both the Spring Boot API and PostgreSQL database remain isolated inside a private Docker network, exposing only ports `80` and `443` to the internet.

```mermaid
flowchart LR
    Client[Mobile App / Client] -->|HTTPS + Cognito JWT| Caddy[Caddy Reverse Proxy :443]
    Caddy -->|HTTP :8080| API[Spring Boot 4 API\nJava 25]
    API -->|JDBC :5432| DB[(PostgreSQL 17)]
    API -.->|JWKS Validation| Cognito[AWS Cognito]
```

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Java 25, Spring Boot 4.2, Spring Security (OAuth2 Resource Server) |
| **Authentication** | AWS Cognito (JWT validation) |
| **Database** | PostgreSQL 17 |
| **Reverse Proxy & TLS** | Caddy 2 (Automatic HTTPS via Let's Encrypt) |
| **Containerization** | Docker (Multi-stage build) & Docker Compose |
| **Cloud Hosting** | AWS EC2 (`t3.micro`, Ubuntu 24.04 LTS, Paris `eu-west-3`) |
| **CI/CD** | GitHub Actions (Automated SSH deployment on push to `master`) |

---

## 🚀 Deployment & CI/CD Pipeline

Every push to the `master` branch triggers the **Deploy to EC2** GitHub Actions workflow:

1. Connects to the EC2 instance over SSH using encrypted repository secrets.
2. Pulls the latest changes from `origin/master`.
3. Rebuilds and restarts the production stack using `compose.prod.yaml`.
4. Prunes dangling Docker images to keep disk usage lean.

---

## 💻 Local vs. Production Setup

* **Local Development (`compose.yaml`):** Spins up only the PostgreSQL database with port `5432` exposed, allowing fast local execution and debugging directly from the IDE.
* **Production (`compose.prod.yaml`):** Orchestrates `db`, `api`, and `caddy` inside an isolated Docker network with environment variables injected via `.env`.

### Environment Variables (`.env`)

| Variable | Description |
| :--- | :--- |
| `DOMAIN` | Subdomain pointing to the EC2 public IP (e.g., `api.yourdomain.me`) |
| `DB_NAME` | PostgreSQL database name |
| `DB_USER` | PostgreSQL username |
| `DB_PASSWORD` | PostgreSQL password |
| `REGION` | AWS Region for Cognito (e.g., `us-east-1`) |
| `USER_POOL_ID` | AWS Cognito User Pool ID |

---

## 📌 API Modules

### 💧 Hydration Tracking (`/api/v1/hydration`)
* Full CRUD support for daily water intake logs.
* Strict multi-tenant isolation enforced via authenticated Cognito `userId` (`sub` claim).
* Standardized REST responses (`200 OK`, `201 Created`, `204 No Content`, `401 Unauthorized`).

---

## 📚 Wiki Navigation

* **Home** *(You are here)*
* *(Adding links to future pages here, e.g., `[[API Reference]]`, `[[Database Schema]]`, `[[Deployment Guide]]`)*
