
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
        PYTHON = "C:/Users/Shrushti Patil/AppData/Local/Python/bin/python.exe"
        DOCKER = "C:/Users/Shrushti Patil/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '"%PYTHON%" app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat '"%DOCKER%" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded!"
            echo "Docker Image: ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
        }

        failure {
            echo "Pipeline failed. Check Console Output."
        }
    }
}
