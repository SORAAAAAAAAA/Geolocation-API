# JLabs Assessment - Backend

## Overview

This directory contains the Express.js backend with a PostgreSQL database. The backend infrastructure is containerized using Docker.

## Technologies Used

### Backend

- Node.js & Express.js
- TypeScript
- PostgreSQL
- JSON Web Tokens (JWT) for Authentication

### Infrastructure

- Docker & Docker Compose

## Prerequisites

Before running the application, ensure you have the following installed on your system:

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- [pnpm](https://pnpm.io/installation) (Package manager)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Must be running to start the backend services)

## Getting Started

Follow these steps to set up and run the backend locally.

### 1. Environment Configuration

Create the necessary environment variable files by copying the provided examples and filling in the appropriate values.

```bash
# In the docker-be directory
cp .env.example .env
cp backend/.env.example backend/.env
```

### 2. Install Dependencies

You need to install dependencies for the backend.

```bash
# Install backend dependencies
cd backend
pnpm install
```

### 3. Start the Backend Services

Ensure Docker Desktop is running. Then, from the `docker-be` directory, launch the containers. This will spin up both the custom application backend and the PostgreSQL database.

```bash
docker compose up --build
```

_(Note: Leave this terminal window open or run with the `-d` flag to run in detached mode)_
