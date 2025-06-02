The web application consists of multiple services, that are deployed on a self-hosted GitHub runner. This GitHub runner is a Raspberry Pi 5, which is always running in my home network.

# Production Deployment
This section goes into detail on how the deployment process of the finished production app looks like.

## CI/CD Pipeline
A self-hosted GitHub runner is used to deploy automatically. Environment variables are used for confidential data like database credentials. To access the environment variables, the GitHub runner accesses GitHub secrets.

## Docker
Since many services with different dependencies have to be running in parallel, docker is the perfect option for hosting my app. I am hosting multiple service containers at once using docker-compose on the GitHub runner.

## Cloudflare
Since the services are running in my home network, they have to be exposed to the internet. This is done via Cloudflare tunneling, so no network ports have to be exposed and connections are made securely.

# Local Deployment
The local development is more straightforward but still worth mentioning.

For deployment always starting docker containers can be very tedious, so I prefer running the frontend and backend applications manually, while the database server still runs in its own docker container.

Commands:
frontend: ng serve
backend: mvn spring:boot-run with .env file