# Node.js REST API with CI/CD Pipeline

A simple Node.js Express REST API with automated CI/CD pipeline using GitHub Actions.

## Application Overview

Simple Node.js Express API with the following endpoints:

- `GET /health` - Returns server status

## Local Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the server:
   ```bash
   npm start
   ```

3. Test the health endpoint:
   ```bash
   curl http://localhost:3000/health
   ```

## Docker Usage

Build the image:
```bash
docker build -t node-rest-api .
```

Run the container:
```bash
docker run -p 3000:3000 node-rest-api
```

## CI/CD Pipeline

The GitHub Actions pipeline automatically:
- Runs on push and pull requests
- Tests the application
- Builds the Docker image
- Runs Docker container for testing
- Validates the health endpoint

**Status**: ✅ Fully operational and tested
