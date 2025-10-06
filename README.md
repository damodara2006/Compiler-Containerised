# Compiler Web Application
<img width="1871" height="1086" alt="image" src="https://github.com/user-attachments/assets/865b2ac0-fbc8-46b7-8058-4fedf6fb96c0" />

This project is a full-stack web application that provides an interactive interface for compiling and running code through a custom backend service. It consists of a frontend built with modern web technologies and a backend that handles code execution.

*This is the same project what i made in [PDP-Compiler](https://github.com/damodara2006/PDP-Compiler) but there i deployed my app using **EC2**, but here i made a single docker image that holds both the frontend and backend,
This project enhances my learning towards **Devops** journey as well as **MERN Stack***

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
   <img width="1690" height="477" alt="Screenshot from 2025-10-07 00-07-02" src="https://github.com/user-attachments/assets/3dd1ed55-01c3-411b-be25-a717c35fb932" />


   ```bash
   cd /home/ubuntu/frontend
   npm run dev -- --host 0.0.0.0
   ```

4. Start the backend:


   <img width="541" height="356" alt="image" src="https://github.com/user-attachments/assets/69e55f80-61d0-489e-af82-75712e95bb3a" />

   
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
