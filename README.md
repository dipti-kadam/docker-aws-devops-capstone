
# Docker AWS DevOps Capstone

A simple Task Management Application built using Docker, Docker Compose, Python Flask, Nginx, and PostgreSQL.

## Project Overview

This project demonstrates a containerized three-tier application with a frontend, backend API, and database.

## Technologies Used

- Docker
- Docker Compose
- Python Flask
- Gunicorn
- Nginx
- PostgreSQL
- HTML, CSS, JavaScript
- Git and GitHub

## Project Architecture

- Frontend: HTML, CSS, JavaScript served through Nginx.
- Backend: Python Flask REST API served using Gunicorn.
- Database: PostgreSQL for storing tasks.
- Docker Compose: Manages all three services.

## Project Structure

```text
docker-aws-devops-capstone/
├── backend/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
├── database/
│   └── init.sql
├── frontend/
│   ├── Dockerfile
│   ├── index.html
│   ├── nginx.conf
│   ├── script.js
│   └── style.css
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

## Prerequisites

- Docker
- Docker Compose
- Git

## Setup Instructions

1. Clone the repository.

```bash
git clone <your-repository-url>
cd docker-aws-devops-capstone
```

2. Create the environment file.

```bash
cp .env.example .env
```

3. Edit `.env` and set a strong database password.

4. Build and start the containers.

```bash
docker compose up -d --build
```

5. Check container status.

```bash
docker compose ps
```

## Access the Application

Open in your browser:

http://localhost

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/health | Backend health check |
| GET | /api/tasks | Get all tasks |
| POST | /api/tasks | Add a new task |

## Useful Docker Commands

```bash
docker compose up -d --build
docker compose ps
docker compose logs
docker compose restart
docker compose down
```

## Data Persistence

PostgreSQL data is stored in a named Docker volume called `postgres_data`, allowing task data to survive container restarts.

## Security

- Database credentials are stored in `.env`.
- `.env` is excluded using `.gitignore`.
- `.env.example` provides a sample configuration.
- PostgreSQL is not exposed directly to the host.

## Author

Dipti Kadam
