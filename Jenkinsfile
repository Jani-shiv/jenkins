pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t static-nginx-site:latest .'
            }
        }

        stage('Deploy Docker Container') {
            steps {
                sh '''
                    echo "Stopping running container if exists..."
                    docker stop static-web-app || true
                    docker rm static-web-app || true
                    echo "Launching updated container..."
                    docker run -d --name static-web-app --restart always -p 80:80 static-nginx-site:latest
                '''
            }
        }

        stage('Verify Deployment Health') {
            steps {
                sh '''
                    sleep 3
                    if [ "$(docker inspect -f '{{.State.Status}}' static-web-app)" != "running" ]; then
                        echo "Container failed to start!" >&2
                        exit 1
                    fi
                    curl -I http://localhost
                '''
            }
        }
    }

    post {
        success {
            echo "CI/CD Pipeline executed successfully! Web app is live."
        }
        failure {
            echo "Pipeline execution failed. Check console output for logs."
        }
    }
}
