
# Task 5: Kubernetes Deployment with Minikube

## 📌 Objective
Deploy and manage applications in a Kubernetes cluster using Minikube.

## 🛠 Tools Used
- Minikube
- kubectl
- Docker

## 📂 Project Structure
- `manifests/deployment.yaml` → Deployment configuration
- `manifests/service.yaml` → Service configuration
- `screenshots/` → Screenshots of running pods and services

## 🚀 Steps Performed
1. Installed Minikube and started a cluster.
2. Created a **Deployment** (`deployment.yaml`) for a sample NGINX Hello App.
3. Created a **Service** (`service.yaml`) to expose the app via NodePort.
4. Verified running pods and services with `kubectl get pods` and `kubectl get svc`.
5. Scaled deployments using `kubectl scale --replicas=3 deployment/hello-deployment`.
6. Checked logs with `kubectl describe pod <pod-name>`.

## 📊 Outcome
Successfully deployed and managed an application in Kubernetes, gaining hands-on experience with deployments, services, and scaling.

## ❓ Interview Prep
- What is Kubernetes?
- What is the role of kubelet?
- Explain pods, deployments, and services.
- How do you scale in Kubernetes?
- What is a namespace?
- Difference between ClusterIP, NodePort, LoadBalancer?
- What are config maps?
- How do you perform rolling updates?

---

📤 **Submission**  
Create a GitHub repository, upload this project, and add your screenshots in the `screenshots/` folder.
