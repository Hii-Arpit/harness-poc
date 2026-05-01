# Harness POC App

A simple Node.js/Express app for exploring Harness CI/CD.

## Structure

```
.
├── app/
│   ├── index.js         # Express app (GET / and GET /health)
│   ├── package.json
│   └── Dockerfile
├── k8s/
│   └── deployment.yaml  # Kubernetes Deployment + Service
└── harness/
    └── pipeline.yaml    # Harness pipeline (CI build + K8s deploy)
```

## Run Locally

```bash
cd app
npm install
npm start
# App available at http://localhost:3000
```

## Docker

```bash
cd app
docker build -t harness-poc-app .
docker run -p 3000:3000 harness-poc-app
```

## Harness Setup Steps

1. **Connect your Git repo** — push this repo to GitHub/GitLab and connect it in Harness under *Connectors*.
2. **Docker connector** — add a Docker Hub connector with your credentials.
3. **K8s connector** — add a Kubernetes cluster connector for your target cluster.
4. **Create Service** — in Harness, create a service pointing to `k8s/deployment.yaml` as the manifest.
5. **Create Environment + Infrastructure** — define your environment (e.g. `dev`) and infrastructure definition with your K8s connector and namespace.
6. **Import pipeline** — create a pipeline using `harness/pipeline.yaml` (update placeholders: `<your_project_identifier>`, `<your_org_identifier>`, `<your_docker_connector>`, `<your_dockerhub_username>`).
7. **Run pipeline** — trigger a run and watch Harness build your Docker image and roll it out to K8s.

## Endpoints

| Endpoint  | Description                        |
|-----------|------------------------------------|
| `GET /`   | Returns version, env, timestamp    |
| `GET /health` | Liveness/readiness probe target |
