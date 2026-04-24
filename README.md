# 🚀 CI/CD Pipeline using Jenkins, Docker & AWS

This project demonstrates an end-to-end DevOps workflow where a static web application is containerized and deployed automatically using Jenkins on an AWS EC2 instance.

---

## 🌐 Live Demo
http://15.206.2.38

---

## 📌 Project Overview

This project automates the process of building, pushing, and deploying a static web application using a CI/CD pipeline.

Whenever the pipeline is triggered, it:
- Pulls code from GitHub
- Builds a Docker image
- Pushes the image to DockerHub
- Deploys the container on AWS EC2

---

## ⚙️ Technologies Used

- Jenkins (CI/CD Automation)
- Docker (Containerization)
- AWS EC2 (Cloud Hosting)
- NGINX (Web Server)
- GitHub (Source Code Management)
- MobaXterm (Remote Server Access)

---

## 🧭 Workflow

1. Created a static web page using HTML & CSS  
2. Dockerized the application using NGINX  
3. Pushed the code to GitHub  
4. Launched an AWS EC2 instance  
5. Installed Docker and Jenkins on EC2  
6. Configured Jenkins and added DockerHub credentials  
7. Created a Jenkins pipeline using Groovy  
8. Automated build, push, and deployment process  
9. Deployed the application and accessed it via EC2 public IP  

---

## 🔄 Jenkins Pipeline Stages

- Pull Code from GitHub  
- Build Docker Image  
- Tag Docker Image  
- Docker Login  
- Push Image to DockerHub  
- Run Container  

---

## 🐳 Dockerfile

```dockerfile
FROM nginx:latest
COPY index.html /usr/share/nginx/html/index.html
