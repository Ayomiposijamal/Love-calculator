# # Love Calculator

Docker Hub: https://hub.docker.com/repositories/ayomiposi001

## What the application does
A simple web app built with Python and Flask. You enter two names and it gives a random love score. Results are saved in a Redis database, and the latest 10 are shown.

## How to build and run it
Open Docker Desktop, then run this in the project folder:

```
docker compose up -d --build
```

Open http://localhost:5000

## How the Docker volume works
The volume `love-data` is mounted at `/data` in the Redis container. Redis saves the results there, so they remain after the containers are stopped or removed.

## How the containers communicate
Docker Compose creates a default network for both containers. The web app reaches the database using its service name, `redis`.

## How to start it using Docker Compose
- Start: `docker compose up -d`
- Check status: `docker compose ps`
- Stop: `docker compose down`

##screenshot <img width="1366" height="768" alt="Container running" src="https://github.com/user-attachments/assets/07f03f9b-3ea8-4621-ad44-03e8acd26dbd" />

<img width="1366" height="768" alt="compose yaml" src="https://github.com/user-attachments/assets/707b3d6b-aa41-4f90-9eaf-bec8bce68bd9" />


