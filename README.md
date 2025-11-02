# MSA Application Repository

This repository contains the microservices application source code.

## Application Structure

- **Backend**: Node.js/Express API (port 3000)
- **Frontend**: React application (port 3000)
- **Database**: MongoDB (used in Kubernetes deployment)

## Local Development

### Prerequisites

- Node.js >= 14
- Docker and Docker Compose (for local development)
- MongoDB (for local development)

### Running Locally

```bash
# Start MongoDB
docker-compose up -d mongodb

# Install backend dependencies
cd src/backend
npm install

# Start backend
npm run dev

# Install frontend dependencies (in another terminal)
cd src/frontend
npm install

# Start frontend
npm start
```

### Docker Build

```bash
# Build backend image
cd src/backend
docker build -t backend:latest .

# Build frontend image
cd src/frontend
docker build -t frontend:latest .
```

## CI/CD Integration

This repository is used by:
- **AWS**: Jenkins CI pipeline builds images and pushes to ECR
- **Azure**: Azure DevOps pipeline builds images and pushes to ACR

## Document Folder

Please add your performance documentation (screenshots, videos) in the `Document/` folder.

