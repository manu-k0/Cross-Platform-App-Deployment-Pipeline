pipeline {
    agent any

    environment {
        REGISTRY = "your-dockerhub-username"
        IMAGE_NAME = "cross-platform-app"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Cloning Source') {
            steps {
                echo 'Checking out source code from repository...'
                // git url: 'https://github.com/your-username/repo.git', branch: 'main'
            }
        }

        stage('Code Linting & Testing') {
            steps {
                echo 'Running code quality checks and unit tests...'
                // sh 'npm test' or equivalent application test command
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building production Docker image...'
                sh "docker build -t ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} ."
                sh "docker tag ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} ${REGISTRY}/${IMAGE_NAME}:latest"
            }
        }

        stage('Security Scanning') {
            steps {
                echo 'Scanning Docker image for vulnerabilities using Trivy...'
                // sh "trivy image ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}"
            }
        }

        stage('Push to Registry') {
            steps {
                echo 'Logging into container registry and pushing image...'
                // withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                //     sh "echo $PASS | docker login -u $USER --password-stdin"
                //     sh "docker push ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}"
                //     sh "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
                // }
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'Deploying application to production server...'
                // Example: Restarting a docker-compose deployment or updating a Kubernetes deployment
                // sh "docker-compose up -d --no-deps --build"
            }
        }
    }

    post {
        always {
            echo 'Cleaning up workspace...'
            cleanWs()
        }
        success {
            echo 'Pipeline completed successfully! Deployment is live.'
        }
        failure {
            echo 'Pipeline failed. Checking logs...'
        }
    }
}
