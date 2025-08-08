🚀 Automate Docker Image Creation & Deployment using Jenkins Pipeline
📌 Overview
This project demonstrates setting up Jenkins from scratch (no pre-built images) to automatically build Docker images and push them to a self-hosted Docker registry using a Jenkins Pipeline.

The pipeline is triggered by source code changes, builds the Docker image from application code, tags it, and pushes it to the private registry.

🛠 Tech Stack
Layer	Tools & Technologies
CI/CD	Jenkins (manual installation)
Containerization	Docker
Registry	Self-hosted Docker Registry
SCM	Git / GitHub / GitLab

📂 Project Workflow
Set up Jenkins

Install Java and Jenkins from official packages (no Docker image pulling).

Install required Jenkins plugins:

Pipeline

Docker Pipeline

Credentials Binding

Configure Jenkins user and global tool settings.

Configure Self-hosted Docker Registry

Set up and run your private registry (e.g., on port 5000).

Test login:

bash
Copy
Edit
docker login <registry_ip>:5000
Jenkins Credentials

Add Docker registry credentials in Manage Jenkins → Credentials.

Use ID: docker-registry-creds (or your custom name).

Pipeline Steps

Pull source code from Git repository.

Build Docker image with application code.

Tag the image for the self-hosted registry.

Push the image to the registry.

📜 Example Jenkinsfile
groovy
Copy
Edit
pipeline {
    agent any

    environment {
        REGISTRY = "192.168.1.100:5000"
        IMAGE_NAME = "myapp"
        DOCKER_CREDS = credentials('docker-registry-creds')
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/username/myapp.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                script {
                    sh "docker build -t ${REGISTRY}/${IMAGE_NAME}:latest ."
                }
            }
        }
        stage('Login to Registry') {
            steps {
                script {
                    sh "echo ${DOCKER_CREDS_PSW} | docker login ${REGISTRY} -u ${DOCKER_CREDS_USR} --password-stdin"
                }
            }
        }
        stage('Push Docker Image') {
            steps {
                script {
                    sh "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
                }
            }
        }
    }
}
▶ Running the Pipeline
Start Jenkins:

bash
Copy
Edit
sudo systemctl start jenkins
Create a Pipeline job in Jenkins and paste the Jenkinsfile.

Run the build manually or trigger via Git webhook.

Verify image in registry:

bash
Copy
Edit
curl -X GET http://192.168.1.100:5000/v2/_catalog
📌 Key Learnings
Manual Jenkins setup provides full control over plugins and environment.

Self-hosted registries ensure secure, local storage of images.

Pipelines make builds and deployments reproducible and automated.
