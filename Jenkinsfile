pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        IMAGE_NAME = 'prema263/kanban-app'
    }

    stages {
        stage('Checkout Source') {
            steps {
                checkout scm
            }
        }

        stage('Prepare Image Tag') {
            steps {
                script {
                    env.GIT_SHA = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()

                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${env.GIT_SHA}"
                }

                echo "Image tag: ${IMAGE_TAG}"
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                        -t "$IMAGE_NAME:$IMAGE_TAG" \
                        -t "$IMAGE_NAME:latest" .
                '''
            }
        }

        stage('Login and Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_PASS'
                    )
                ]) {
                    sh '''
                        set +x
                        trap 'docker logout >/dev/null 2>&1 || true' EXIT

                        echo "$DOCKERHUB_PASS" | docker login \
                            -u "$DOCKERHUB_USER" \
                            --password-stdin

                        docker push "$IMAGE_NAME:$IMAGE_TAG"
                        docker push "$IMAGE_NAME:latest"
                    '''
                }
            }
        }

        stage('Deploy to EC2') {
            steps {
                script {
                    env.PREVIOUS_IMAGE = sh(
                        script: "docker inspect --format='{{.Config.Image}}' kanban-container 2>/dev/null || true",
                        returnStdout: true
                    ).trim()
                }

                sh '''
                    docker pull "$IMAGE_NAME:$IMAGE_TAG"

                    docker stop kanban-container || true
                    docker rm kanban-container || true

                    docker run -d \
                        --name kanban-container \
                        --restart unless-stopped \
                        --memory=512m \
                        --cpus=0.5 \
                        -p 8081:8080 \
                        "$IMAGE_NAME:$IMAGE_TAG"
                '''
            }
        }

        stage('Health Check') {
            steps {
                sh '''
                    for i in $(seq 1 12); do
                        if curl -fsS http://localhost:8081/ >/dev/null; then
                            echo "Application health check passed"
                            exit 0
                        fi

                        echo "Waiting for application..."
                        sleep 5
                    done

                    echo "Health check failed"
                    exit 1
                '''
            }
        }
    }

    post {
        failure {
            script {
                if (env.PREVIOUS_IMAGE?.trim()) {
                    echo "Deployment failed. Rolling back to ${env.PREVIOUS_IMAGE}"

                    sh '''
                        docker rm -f kanban-container || true

                        docker run -d \
                            --name kanban-container \
                            --restart unless-stopped \
                            --memory=512m \
                            --cpus=0.5 \
                            -p 8081:8080 \
                            "$PREVIOUS_IMAGE"
                    '''
                }
            }
        }

        success {
            echo 'CI/CD pipeline completed successfully'
        }
    }
}
