# Docker & Kubernetes Local Setup Assessment

## Overview

This project demonstrates how to containerize a simple web application using Docker and deploy it to a local Kubernetes cluster.

The goal of the assessment is to verify understanding of the basic container workflow including:

* Building a Docker image
* Running containers locally
* Deploying the same containerized application in Kubernetes
* Accessing the application from a browser

---

## Project Structure

```
docker-k8s-assessment
│
├── index.html
├── Dockerfile
├── k8s-deployment.yaml
├── k8s-service.yaml
├── screenshots
│   ├── docker-container-running.png
│   ├── kubernetes-pods-running.png
│   └── browser-output.png
└── README.md
```

---

## Tools Used

* Docker Desktop for macOS
* Kubernetes (enabled in Docker Desktop)
* kubectl CLI
* Nginx base image

---

## Step 1: Build Docker Image

Build the Docker image using the Dockerfile.

```
docker build -t my-web-app .
```

Verify the image:

```
docker images
```

---

## Step 2: Run Docker Container

Run the container and expose it on port 8080.

```
docker run -d -p 8080:80 my-web-app
```

Access the application in the browser:

```
http://localhost:8080
```

---

## Step 3: Deploy Application to Kubernetes

Apply the Kubernetes deployment:

```
kubectl apply -f k8s-deployment.yaml
```

Apply the Kubernetes service:

```
kubectl apply -f k8s-service.yaml
```

Verify the pods:

```
kubectl get pods
```

Verify the service:

```
kubectl get services
```

---

## Step 4: Access the Application via Kubernetes

Use port-forwarding to access the service.

```
kubectl port-forward service/web-service 8081:80
```

Open the application in the browser:

```
http://localhost:8081
```

---

## Screenshots

The repository contains screenshots showing:

* Docker container running
* Kubernetes pods running
* Application accessible from browser

These screenshots confirm the successful deployment of the application using both Docker and Kubernetes.

---

## Conclusion

This project demonstrates the basic workflow of containerizing an application using Docker and deploying it to a Kubernetes cluster. The same container image is used in both environments, showcasing how containerized applications can be consistently deployed across different platforms.
