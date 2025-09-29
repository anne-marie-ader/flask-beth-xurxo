# Flask App in Docker

## 📌 Objective
This project demonstrates how to dockerize a simple Flask application and explore basic Docker networking.

## 🚀 Features
- `/` → "Hello from Dockerized Flask App!"
- `/about` → "This is a simple Flask app running inside Docker"
- `/status` → "App is running fine!"

## 🛠️ Steps to Build & Run

1. **Clone the repo**  
   ```bash
   git clone https://github.com/<beth-xurxo>/flask-docker-assignment.git
   cd flask-docker-assignment

# codes used:
  to build docker image: docker build -t flask-docker:1.0 .

  run container: docker run -d -p 8080:5000 --name flask-container flask-docker:1.0

# accessing browser via the following:
http://localhost:8080/

http://localhost:8080/about

http://localhost:8080/status

# Explore networking :
docker network ls
docker inspect flask-container

# Stop and remove container:
docker stop flask-container
docker rm flask-container

## 📸 Screenshots

### Home Page (`/`)
![Home Page](screenshots/home.png)

### About Page (`/about`)
![About Page](screenshots/about.png)

### Status Page (`/status`)
![Status Page](screenshots/status.png)

### Docker Networking
![Docker Network](screenshots/docker_network.png)



