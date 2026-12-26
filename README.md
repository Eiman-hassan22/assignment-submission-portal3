# Assignment Submission Portal

## Project Description
The Assignment Submission Portal is a Flask-based web application. This project demonstrates DevOps practices using Docker, Docker Compose, Jenkins, GitHub, and automated testing.

## Technologies Used
- Python
- Flask
- Pytest
- Docker
- Docker Compose
- Jenkins
- GitHub
- Docker Hub

## 1. Run Using Docker

Build the Docker image:

```bash
docker build -t assignment-portal:latest .
```

Run the application:

```bash
docker run -d -p 5000:5000 --name assignment-portal -v assignment_portal_data:/app/data assignment-portal:latest
```

Open the application at:

http://localhost:5000

## 2. Run Using Docker Compose

Build and start the application:

```bash
docker compose up -d --build
```

Check running services:

```bash
docker compose ps
```

Run automated tests:

```bash
docker compose run --rm test
```

Stop the services:

```bash
docker compose down
```

## 3. Data Persistence

The application uses a named Docker volume to preserve submission data. This allows saved submissions to remain available after containers are stopped and recreated.

## 4. Jenkins CI/CD Pipeline

Jenkins is integrated with GitHub to automate the application workflow.

Pipeline stages include:
- Checkout
- Verify Docker
- Build
- Test
- Deploy

A GitHub webhook is used to trigger Jenkins when code changes are pushed.

## 5. Automated Testing

Pytest is used to test application functionality. Test results are also published in Jenkins.

## 6. Docker Hub

The application Docker image is available at:

https://hub.docker.com/repository/docker/emanhassan999/assignment-submission-portal/general

## 7. Docker Health Check

A Docker Health Check is configured to monitor application availability. The container was verified with the healthy status.

## Conclusion

This project demonstrates containerization, automated testing, CI/CD integration, deployment, data persistence, image publishing, and application health monitoring.
