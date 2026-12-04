pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        IMAGE_NAME = 'prema263/kanban-app'
        NGINX_CONFIG = '/etc/nginx/conf.d/kanban.conf'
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

        stage('Identify Active Slot') {
            steps {
                script {
                    env.ACTIVE_PORT = sh(
                        script: "grep -oE 'proxy_pass http://127\\\\.0\\\\.0\\\\.1:[0-9]+' '$NGINX_CONFIG' | tail -1 | grep -oE '[0-9]+$'",
                        returnStdout: true
                    ).trim()

                    if (!(env.ACTIVE_PORT in ['8082', '8083'])) {
                        error("Unexpected active port: ${env.ACTIVE_PORT}")
                    }

                    env.TARGET_PORT = env.ACTIVE_PORT == '8082' ? '8083' : '8082'

                    env.ACTIVE_CONTAINER = env.ACTIVE_PORT == '8082' ?
                        'kanban-green' : 'kanban-blue'

                    env.TARGET_CONTAINER = env.TARGET_PORT == '8082' ?
                        'kanban-green' : 'kanban-blue'

                    env.TRAFFIC_SWITCHED = 'false'

                    echo "Active container: ${env.ACTIVE_CONTAINER}"
                    echo "Target container: ${env.TARGET_CONTAINER}"
                    echo "Target port: ${env.TARGET_PORT}"
                }
            }
        }

        stage('Deploy New Container') {
            steps {
                sh '''
                    docker pull "$IMAGE_NAME:$IMAGE_TAG"

                    docker rm -f "$TARGET_CONTAINER" || true

                    docker run -d \
                        --name "$TARGET_CONTAINER" \
                        --restart unless-stopped \
                        --memory=512m \
                        --cpus=0.5 \
                        -p "127.0.0.1:$TARGET_PORT:8080" \
                        "$IMAGE_NAME:$IMAGE_TAG"
                '''
            }
        }

        stage('Health Check New Container') {
            steps {
                sh '''
                    for i in $(seq 1 12); do
                        if curl -fsS "http://127.0.0.1:$TARGET_PORT/" >/dev/null; then
                            echo "New container health check passed"
                            exit 0
                        fi

                        echo "Waiting for new container..."
                        sleep 5
                    done

                    echo "New container health check failed"
                    exit 1
                '''
            }
        }

        stage('Switch Nginx Traffic') {
            steps {
                sh '''
                    sudo -n sed -i \
                        "s|proxy_pass http://127.0.0.1:$ACTIVE_PORT;|proxy_pass http://127.0.0.1:$TARGET_PORT;|" \
                        "$NGINX_CONFIG"

                    sudo -n nginx -t

                    sudo -n systemctl reload nginx
                '''

                script {
                    env.TRAFFIC_SWITCHED = 'true'
                }
            }
        }

        stage('Verify Application') {
            steps {
                sh '''
                    for i in $(seq 1 12); do
                        if curl -fsS http://127.0.0.1:8081/ >/dev/null; then
                            echo "Application is healthy through Nginx"
                            exit 0
                        fi

                        echo "Waiting for application through Nginx..."
                        sleep 5
                    done

                    echo "Application verification failed"
                    exit 1
                '''
            }
        }

        stage('Remove Old Container') {
            steps {
                sh '''
                    docker rm -f "$ACTIVE_CONTAINER" || true
                    echo "Old container removed"
                '''
            }
        }
    }

    post {
        failure {
            script {
                if (env.ACTIVE_PORT?.trim() && env.TARGET_PORT?.trim()) {
                    echo 'Deployment failed. Restoring traffic to the previous container.'

                    sh '''
                        sudo -n sed -i \
                            "s|proxy_pass http://127.0.0.1:$TARGET_PORT;|proxy_pass http://127.0.0.1:$ACTIVE_PORT;|" \
                            "$NGINX_CONFIG" || true

                        sudo -n nginx -t &&
                        sudo -n systemctl reload nginx || true

                        docker rm -f "$TARGET_CONTAINER" || true
                    '''
                }
            }
        }

        success {
            echo 'Blue-green deployment completed successfully'
        }
    }
}
