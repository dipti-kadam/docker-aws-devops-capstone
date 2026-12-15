# Docker AWS DevOps Capstone

A containerized Task Management Application deployed on AWS EC2 using Docker Compose, Flask, Nginx, and PostgreSQL.

## Project Overview

This project demonstrates a three-tier application architecture with a frontend, backend REST API, and PostgreSQL database.

The application was first tested locally using Docker Compose and then successfully deployed on an AWS EC2 instance.

## Technologies Used

- AWS EC2
- Docker
- Docker Compose
- Python Flask
- Gunicorn
- Nginx
- PostgreSQL 16
- HTML, CSS, JavaScript
- Git and GitHub
- Ubuntu Server 24.04 LTS

## Project Architecture

- **Frontend:** HTML, CSS, and JavaScript served through Nginx.
- **Backend:** Flask REST API served using Gunicorn.
- **Database:** PostgreSQL for persistent task storage.
- **Docker Compose:** Manages the frontend, backend, and database containers.
- **AWS EC2:** Hosts the containerized application.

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

- Docker Engine
- Docker Compose
- Git
- AWS account (for cloud deployment)

## Local Setup Instructions

1. Clone the repository.

```bash
git clone https://github.com/dipti-kadam/docker-aws-devops-capstone.git
cd docker-aws-devops-capstone
```

2. Create the environment file.

```bash
cp .env.example .env
```

3. Edit `.env` and configure a strong database password.

4. Build and start the containers.

```bash
docker compose up -d --build
```

5. Check container status.

```bash
docker compose ps
```

## AWS EC2 Deployment

The application was successfully deployed on an AWS EC2 instance with the following configuration:

| Configuration | Details |
|---|---|
| Cloud Provider | AWS |
| Region | Asia Pacific (Mumbai) |
| Region Code | ap-south-1 |
| Operating System | Ubuntu Server 24.04 LTS |
| Instance Type | t3.micro |
| Storage | 20 GiB gp3 |
| Container Platform | Docker Engine and Docker Compose |

### Deployment Steps

1. Launch an Ubuntu EC2 instance.
2. Configure the security group to allow SSH (port 22) from a trusted IP and HTTP (port 80) for application access.
3. Connect to the EC2 instance.
4. Install Docker Engine, Docker Compose, and Git.
5. Clone the GitHub repository.

```bash
git clone https://github.com/dipti-kadam/docker-aws-devops-capstone.git
cd docker-aws-devops-capstone
```

6. Create and configure the environment file.

```bash
cp .env.example .env
nano .env
```

7. Validate the Docker Compose configuration.

```bash
sudo docker compose config --quiet
```

8. Build and deploy the application.

```bash
sudo docker compose up -d --build
```

9. Verify the running containers.

```bash
sudo docker compose ps
```

10. Access the application using the EC2 public IPv4 address:

```text
http://EC2-PUBLIC-IP
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/health | Backend health check |
| GET | /api/tasks | Retrieve all tasks |
| POST | /api/tasks | Add a new task |

## Deployment Verification

The following tests were successfully performed on the EC2 deployment:

- All three Docker containers reached healthy status.
- The Task Manager application opened using the EC2 public IP.
- A task was successfully added through the application.
- The backend health endpoint returned a healthy status.
- The API returned the stored task data.
- Database persistence was verified after restarting the containers.

### Verification Commands

Check container health:

```bash
sudo docker compose ps
```

Check API health:

```bash
curl http://localhost/api/health
```

Retrieve tasks:

```bash
curl http://localhost/api/tasks
```

## Data Persistence

PostgreSQL data is stored in a named Docker volume called `postgres_data`.

The named volume preserves task data across container restarts. Database persistence was verified during the AWS deployment.

## Security

- Database credentials are stored in the `.env` file.
- `.env` is excluded from Git using `.gitignore`.
- `.env.example` provides sample configuration.
- PostgreSQL is not exposed directly to the public internet.
- SSH access is restricted to a trusted IP address.

## Useful Docker Commands

```bash
# Start containers
sudo docker compose up -d

# Build and start containers
sudo docker compose up -d --build

# Check container status
sudo docker compose ps

# View logs
sudo docker compose logs

# Restart containers
sudo docker compose restart

# Stop and remove containers
sudo docker compose down
```

**Note:** Avoid using `docker compose down -v` unless you intentionally want to delete the database volume and its stored data.

## AWS Cost Management

The EC2 instance was stopped after deployment testing to reduce ongoing compute costs. EBS storage and applicable public IPv4 charges may still apply.

## Author

Dipti Kadam

GitHub: https://github.com/dipti-kadam
