Project-02: Docker, Jenkins and AWS CI/CD Pipeline

Project Overview
This project deploys the Kanban Dashboard application to AWS EC2 using
Docker and Jenkins. Jenkins builds the application, creates versioned
Docker images, pushes them to Docker Hub, and deploys them using
blue-green deployment.

Objectives
- Containerize the Kanban Dashboard with Docker.
- Automate build and deployment through Jenkins.
- Trigger Jenkins using a GitHub webhook.
- Publish versioned images to Docker Hub.
- Apply container security settings and resource limits.
- Validate the replacement container before switching traffic.
- Reduce deployment downtime using blue-green deployment.

Technology Stack
- AWS EC2, Amazon Linux 2023
- Docker
- Jenkins
- GitHub
- Docker Hub
- Nginx
- Trivy
- Node.js and Vite
  
Repositories
Application source:
https://github.com/Vennilavanguvi/kanban-dashboard.git

Deployment repository: https://github.com/Prema-MK/mygitrepo

Branch: project02

Docker Hub image: prema263/kanban-app

Architecture and Workflow
1. Developer pushes code to GitHub.
2. GitHub webhook triggers Jenkins.
3. Jenkins checks out the project02 branch.
4. Jenkins builds a Docker image and tags it with the build number and
   Git commit.
5. Jenkins scans the image and pushes versioned tags and latest to
   Docker Hub.
6. Jenkins identifies the active blue or green slot.
7. Jenkins starts the new container on the inactive port.
8. Jenkins checks the new container's health.
9. Nginx switches traffic to the new healthy container.
10. Jenkins verifies the application and removes the old container.
    
Blue-Green Deployment
Backend slots:
- Blue: 8082
- Green: 8083
Nginx listens on port 8081 and proxies requests to the active slot.

Jenkins starts the replacement container on the inactive slot and checks
it before switching traffic. After Nginx switches to the new slot,
Jenkins verifies the application and removes the old container. This
reduces downtime during releases.
Docker Image and Security
The Dockerfile uses a multi-stage build:
- Build stage uses Node.js 22 Alpine to install dependencies and build
  the frontend.
- Runtime stage uses Nginx unprivileged Alpine to serve the built
  frontend.
Implemented controls:
- Non-root runtime user.
- Docker health check.
- Memory limit: 512 MB.
- CPU limit: 0.5 CPU.
- .dockerignore to exclude unnecessary build files.
- .gitignore to avoid committing local and sensitive files.
- Jenkins Credentials for Docker Hub authentication.
  
Jenkins Pipeline Stages
1. Checkout Source
2. Prepare Image Tag
3. Build Docker Image
4. Login and Push to Docker Hub
5. Identify Active Slot
6. Deploy New Container
7. Health Check New Container
8. Switch Nginx Traffic
9. Verify Application
10. Remove Old Container
The pipeline includes failure handling to restore traffic to the
previous slot when a deployment fails after traffic switching.
Configuration
Jenkins Docker Hub credential ID: dockerhub-credentials

Nginx configuration:

/etc/nginx/conf.d/kanban.conf

Traffic-switch script:

/usr/local/bin/kanban-switch.sh

The switch script accepts backend ports 8082 and 8083, validates the
Nginx configuration, and reloads Nginx.

Do not store passwords, access keys, tokens, or other secrets in this
repository. Store credentials in Jenkins Credentials.
Application URL
http://50.16.102.225:8081

If the EC2 public IP changes, use the current public IPv4 address from
the EC2 console.
Validation
After a successful Jenkins build, verify:
- Jenkins Stage View shows successful stages.
- New container health check passes.
- Nginx points to the active backend port.
- Application loads through port 8081.
- Old container is removed after successful verification.
  
Useful commands:
sudo docker ps
sudo docker logs <container-name>
sudo docker inspect <container-name>
sudo cat /etc/nginx/conf.d/kanban.conf
sudo nginx -t
curl -I http://127.0.0.1:8081
Vulnerability Scanning
Trivy was used to scan the Docker image. Review and document the
reported vulnerabilities, including severity and affected packages.
Screenshots and Evidence
Save screenshots in a screenshots folder and update these filenames to
match your evidence:
- screenshots/jenkins-stage-view.png - Successful Jenkins Stage
  View.
- screenshots/jenkins-console.png - Successful deployment console.
- screenshots/dockerhub-tags.png - Docker Hub image tags.
- screenshots/github-webhook.png - Successful webhook delivery.
- screenshots/application.png - Running Kanban Dashboard.
- screenshots/docker-containers.png - Container status and health.
- screenshots/nginx-config.png - Nginx proxy target.
- screenshots/blue-green-deployment.png - Blue-green deployment
  stages.
  
Project Outcome
The Kanban Dashboard is deployed to AWS EC2 through a Jenkins CI/CD
pipeline. GitHub webhook integration triggers builds automatically.
Blue-green deployment validates the replacement container before
switching traffic, reducing downtime during updates.
