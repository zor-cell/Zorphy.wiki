The web application consists of multiple services which need to be deployed to the internet. This page goes into detail about the deployment process for production and development.

# Production Deployment
To properly deploy the app on any code updates for anyone to use online, a few steps are required. The design choices and security policies are explained in detail below.

## CI/CD Pipeline
A self-hosted GitHub runner is used to deploy code, that is pushed to the master branch, automatically. This GitHub runner is a **Raspberry Pi 5** in my home network. Should performance be an issue (which is not realistic for a simple web app like this), the configurations can easily be applied to any other servers, only very few extra dependencies are needed.

In the pipeline deployment, environment variables are used for information like database credentials. These variables are defined in GitHub secrets, so the runner can access them.

## Docker
The app currently consists of the following services:
* **Spring Boot** backend server
* **nginx** frontend server (files are built with **Angular**)
* **PostgreSQL** database server
* **Redis** session storage

To manage and host all of these services the app is using **Docker**, more specifically **Docker Compose**. Each service runs in a different docker container that expose necessary ports to the Raspberry Pi host server.
This allows for clean service separation and if necessary services can easily connect to each other through the Docker Compose Network.

Since many services with different dependencies have to be running in parallel, docker is the perfect option for hosting my app. I am hosting multiple service containers at once using docker-compose on the GitHub runner.

## Cloudflare
As mentioned, the services are running on the Raspberry Pi in my home network. They need to be exposed to the internet, which is done with **Cloudflare** tunneling. This avoids exposing my home network ports to the internet, which would be a security vulnerability. The Cloudflare tunnel acts as a reverse proxy so my services are only exposed to the Cloudflare global network.

The tunnel is configured to expose the following services:
* backend - [https://server.zorphy.net](https://server.zorphy.net/)
* frontend - [https://zorphy.net](https://zorphy.net)
* SSH - The SSH connection is configured to allow access to my host network via SSH from anywhere. The login is public key-only, so that the server can only be accessed from my devices.

The tunnel connection works with **cloudflared**, a lightweight server-side daemon that is installed on the host server.

***

# Development Deployment
In development many changes occur frequently, which is why always running the docker containers can be slow and tedious. This is why running the services manually is better suited for development.

## Environment variables
To keep confidential information hidden, a `.env` file is used with the following properties:
```
POSTGRES_USER=x
POSTGRES_PASSWORD=x
POSTGRES_DB=x
```

## Backend
To run the backend server locally, run the following command in the directory `backend/`:
```
mvn spring:boot-run
```
Environment variables have to be set in terminal for this to work correctly.

## Frontend
To run the frontend server locally, run the following command in the directory `frontend/`:
```
npm install
```
```
ng serve
```

## Database / Session storage
The database and session storage has to persist data locally, which is why simply running the database docker container locally is the easiest way to use it.

Run this command in the main directory:
```
docker compose up postgres redis
```