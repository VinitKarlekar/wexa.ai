# Wexa.ai Next.js Application

## Setup Instructions

1. Clone the repository:
   ```bash
   git clone https://github.com/your-github-username/wexa.ai.git
   cd wexa.ai
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

## Local Run Commands

- Run development server:
  ```bash
  npm run dev
  ```

- Build the application:
  ```bash
  npm run build
  ```

- Start the production server:
  ```bash
  npm start
  ```

## Docker

- Build Docker image locally:
  ```bash
  docker build -t wexa.ai .
  ```

- Run Docker container locally:
  ```bash
  docker run -p 3000:3000 wexa.ai
  ```

## GitHub Actions

- On push to `main` branch, the workflow builds the Docker image and pushes it to GitHub Container Registry (GHCR) with tags `latest` and commit SHA.

## Kubernetes Deployment (Minikube)

1. Start Minikube:
   ```bash
   minikube start
   ```

2. Apply Kubernetes manifests:
   ```bash
   kubectl apply -f k8s/deployment.yaml
   kubectl apply -f k8s/service.yaml
   ```

3. Access the application:
   - Get Minikube IP:
     ```bash
     minikube ip
     ```
   - Access the app at `http://<minikube-ip>:30080`

## Notes

- Replace `your-github-username` in the Kubernetes manifests and README with your actual GitHub username.
- Ensure you have Docker, Minikube, kubectl installed and configured.
- GitHub Container Registry requires authentication; the workflow uses GitHub token for this.
