pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t kanban-secure .'
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker stop kanban-container || true
                    docker rm kanban-container || true
                    docker run -d --name kanban-container \
                        -p 8081:8080 \
                        kanban-secure
                '''
            }
        }

        stage('Verify Application') {
            steps {
                sh 'curl -f http://localhost:8081/'
            }
        }
    }
}
