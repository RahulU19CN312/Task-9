# DevOps Task 9 – Docker Basics

## Objective
Learn Docker fundamentals by containerizing a simple application.

## Tools Used
- Docker
- CentOS Stream 10
- Python Flask

## Steps Performed
1. Installed Docker and verified setup
2. Created a Flask application
3. Wrote Dockerfile
4. Built Docker image
5. Ran container and exposed port
6. Inspected logs and containers
7. Cleaned up containers and images

## How to Run
```bash
docker build -t flask-docker-task9 .
docker run -d -p 5000:5000 flask-docker-task9
