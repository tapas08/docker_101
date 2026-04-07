# Docker Introduction Lecture

This repository contains materials and examples for an introductory lecture on Docker. The session covers fundamental Docker concepts including building images, Dockerfile structure, and using Docker Compose for application orchestration.

## Learning Objectives

By the end of this lecture, you will be able to:

- Understand what Docker is and why it's useful for development and deployment
- Write basic Dockerfiles to containerize applications
- Build Docker images from Dockerfiles
- Use Docker Compose to orchestrate multi-container applications
- Deploy simple backend and frontend applications using Docker

## Project Structure

```
docker_session/
├── Dockerfile.backend          # Dockerfile for the backend Flask application
├── Dockerfile.frontend         # Dockerfile for the frontend HTML application
├── README.md                   # This file
├── apps/
│   ├── backend/                # Source code for the Flask backend app (to be added)
│   └── frontend/               # Source code for the HTML frontend app (to be added)
└── docker-compose.yml          # Docker Compose configuration (to be added)
```

## Prerequisites

Before starting this lecture, ensure you have the following installed:

- Docker (version 20.10 or later)
- Docker Compose (version 1.29 or later)
- Git (for cloning this repository)

You can download Docker from [docker.com](https://www.docker.com/get-started).

## Setup Instructions

1. Clone this repository:
   ```bash
   git clone <repository-url>
   cd docker_session
   ```

2. The application source code will be added to the `apps/` directory during the lecture.

## Docker Concepts Covered

### 1. Building Images
- Learn how to create Docker images from applications
- Understand the difference between images and containers

### 2. Dockerfile Structure
- Explore the syntax and best practices for writing Dockerfiles
- Common instructions: FROM, COPY, RUN, CMD, etc.

### 3. Docker Compose for Orchestration
- Use Docker Compose to define and run multi-container applications
- Understand services, networks, and volumes

## Building Images

You can build the Docker images individually using the `docker build` command:

### Backend Image
```bash
docker build -f Dockerfile.backend -t docker-session-backend .
```

### Frontend Image
```bash
docker build -f Dockerfile.frontend -t docker-session-frontend .
```

## Running the Applications

Once the applications are added:

1. Build the images:
   ```bash
   docker-compose build
   ```

2. Start the services:
   ```bash
   docker-compose up
   ```

3. Access the applications:
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:8000

## Applications Overview

### Backend (Flask)
A simple Flask application that provides REST API endpoints. The Dockerfile will demonstrate how to containerize a Python application.

### Frontend (HTML)
A basic HTML/CSS/JavaScript application served by a web server. The Dockerfile will show how to containerize static web content.

## Contributing

This repository is for educational purposes. If you find any issues or have suggestions for improvements, please open an issue or submit a pull request.
