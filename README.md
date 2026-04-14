# React Docker CI/CD Application

This project demonstrates containerization of a React application using Docker multi-stage builds and deployment using Nginx.

## 🚀 Features

- Multi-stage Docker build (Node + Nginx)
- Production-ready React build
- Lightweight optimized Docker image
- Nginx server configuration
- Gzip compression enabled
- Static asset caching
- CI/CD pipeline using GitHub Actions

## 🛠️ Tech Stack

- React 18
- Docker
- Nginx
- GitHub Actions

## 📦 Project Structure


react-docker-cicd/
│
├── client/ # React app
├── Dockerfile # Multi-stage build
├── nginx.conf # Nginx config
├── .github/workflows/ # CI/CD pipeline
└── README.md


## ⚙️ Docker Setup

### Build Image


docker build -t react-docker-app .


### Run Container


docker run -p 8080:8080 react-docker-app


### Access Application


http://localhost:8080


## 🔄 CI/CD Pipeline

- Triggered on push to main branch
- Builds Docker image
- Pushes to container registry
- Supports automated deployment workflow

## 📸 Output

- React app running via Nginx on port 8080
- Optimized Docker image
- Automated pipeline execution

## 👨‍💻 Author

Shaman Sharma