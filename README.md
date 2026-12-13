# Docker + Kubernetes Project

تطبيق ويب بسيط (HTML/CSS/JS) متغلف بـ Docker على nginx:alpine ومتنشر على Kubernetes بـ 3 Replicas.

## الهيكل
├── src/ (index.html, style.css, script.js)
├── k8s/deployment.yaml
├── Dockerfile
└── .github/workflows (CI: build + push to Docker Hub)

## Docker Hub
https://hub.docker.com/r/youssefgamal5270/docker-kubernetes-project

## التشغيل بـ Docker
docker pull youssefgamal5270/docker-kubernetes-project:latest
docker run -d -p 8080:80 youssefgamal5270/docker-kubernetes-project:latest
افتح http://localhost:8080

## التشغيل على Kubernetes
minikube start
kubectl apply -f k8s/deployment.yaml
kubectl get pods
minikube service docker-kubernetes-project-svc --url

## الفريق
- سيف: Frontend
- روضة: Docker Image
- حنين: Kubernetes Deployment
- يوسف: Integration & Testing
