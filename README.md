# Compiler Web Application

This project is a full-stack web application that provides an interactive interface for compiling and running code through a custom backend service. It consists of a frontend built with modern web technologies and a backend that handles code execution.

Both the frontend and backend are packaged into a single Docker image for ease of deployment.

## Features

- Web-based user interface for writing and running code
- Backend service to compile and execute submitted code
- Dockerized setup for portability and isolation

## Docker Image

Docker Hub: [`damodara2006/compiler`](https://hub.docker.com/r/damodara2006/compiler)

## Getting Started

### Prerequisites

- Docker installed on your system

### Pull the docker image:
```bash
docker pull damodara2006/compiler
```

### Run the Application

To start the application using Docker:

```bash
docker run -itd -p 5173:5173 -p 5001:5001 damodara2006/compiler
```

- This will start the container in detached mode.
- Port `5173` exposes the frontend.
- Port `5001` exposes the backend API.

### Accessing the Application

Once the container is running:

- Open your browser and go to: [http://localhost:5173](http://localhost:5173)

### Development Access (Inside the Container)

To run the services manually (for development or debugging):

1. Access the container shell:

   ```bash
   docker exec -it <container_id_or_name> bash
   ```

2. Start the frontend:

   ```bash
   cd /home/ubuntu/frontend
   npm run dev -- --host 0.0.0.0
   ```

3. Start the backend:

   ```bash
   cd /home/ubuntu/backend
   npm run dev
   ```

## Project Structure

```
/home/ubuntu
├── frontend   # Frontend source code (Vite, React, etc.)
└── backend    # Backend code (API, compiler service)
```

## How It Works

- The **frontend** provides a user-friendly interface where users can write and submit code.
- The **backend** receives the submitted code, compiles it, and returns the output.
- Both services are bundled in the same Docker container and communicate internally.
- The container exposes both services through port mapping so they are accessible from the host.
