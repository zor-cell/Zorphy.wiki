The web application consists of multiple services, that are deployed on a self-hosted GitHub runner. This GitHub runner is a Raspberry Pi 5, which is always running in my home network.

## Docker
Since many services with different dependencies have to be running in parallel, docker is the perfect option for hosting my app. I am hosting multiple service containers at once using docker-compose on the GitHub runner.

## Cloudflare
Since the services are running in my home network, they have to be exposed to the internet. This is done via Cloudflare tunneling. 