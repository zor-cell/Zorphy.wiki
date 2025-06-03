The web application consists of multiple services which need to be deployed to the internet. This page goes into detail about the deployment process for production and development.

## Production Deployment
The deployment of the production web app consists of a few different steps.

### CI/CD Pipeline
A self-hosted GitHub runner is used to deploy code on push to the master branch automatically. This GitHub runner is a Raspberry Pi 5 in my home network.

In the pipeline deployment, environment variables are used for information like database credentials. These variables are defined in GitHub secrets, so the runner can access them.

### Docker
Since many services with different dependencies have to be running in parallel, docker is the perfect option for hosting my app. I am hosting multiple service containers at once using docker-compose on the GitHub runner.

### Cloudflare
Since the services are running in my home network, they have to be exposed to the internet. This is done via Cloudflare tunneling, so no network ports have to be exposed and connections are made securely.

# Local Deployment
The local development is more straightforward but still worth mentioning.

For deployment always starting docker containers can be very tedious, so I prefer running the frontend and backend applications manually, while the database server still runs in its own docker container.

Commands:
frontend: ng serve
backend: mvn spring:boot-run with .env file