# Running the Sandbox

## Running Locally (Option A)

The first option to run the project locally, is to simply clone this repository and start using Docker Compose

```
# Go to the project folder after cloning
docker-compose -f docker-compose.yaml up
```

This will start two containers, one with the application (frontend+apis) and one with a MongoDB instance to store the Sandbox Data.

After that, the application will be available on port ```3002``` locally.

## Running Locally (Option B)

TBD (VSCode)

## Runnin on Kubernetes

TBD (Helm Deployment)