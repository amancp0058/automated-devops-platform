pipeline {

    agent any

    options {
        timestamps()
        skipDefaultCheckout(true)
    }

    environment {
        // Application repository
        APP_REPO = 'https://github.com/amancp0058/devops-demo-flask.git'
        APP_BRANCH = 'dev1'
        APP_DIR = 'app-source'

        // EC2 deployment
        EC2_HOST = '16.171.182.218'
        EC2_USER = 'ubuntu'
        SSH_KEY = '/var/lib/jenkins/.ssh/automated-devops-server.pem'

        REMOTE_BASE = '/opt/automated-devops/releases'
        DEPLOY_PROJECT = 'automated-devops'

        APP_NAME = 'automated-devops-app'
        DEPLOY_PORT = '7001'
    }

    stages {

        stage('Checkout Platform') {
            steps {
                echo 'Checking out DevOps automation platform'
                checkout scm
            }
        }

        stage('Checkout Application') {
            steps {
                dir("${APP_DIR}") {
                    git branch: "${APP_BRANCH}",
                        credentialsId: 'github-pat',
                        url: "${APP_REPO}"
                }
            }
        }

        stage('Validate Application') {
            steps {
                sh '''
                    test -f "$APP_DIR/app.py"
                    test -f "$APP_DIR/requirements.txt"

                    echo "Application files verified"
                '''
            }
        }

        stage('Analyze Application') {
            steps {
                sh '''
                    python3 generator/universal_generate.py "$APP_DIR"
                '''
            }
        }

        stage('Generate Infrastructure') {
            steps {
                sh '''
                    python3 generator/infrastructure_builder.py "$APP_DIR"
                '''
            }
        }

        stage('Validate Docker Compose') {
            steps {
                sh '''
                    export APP_IMAGE="${APP_NAME}:build-${BUILD_NUMBER}"
                    export DEPLOY_PORT="$DEPLOY_PORT"

                    docker compose \
                        --project-directory "$WORKSPACE/$APP_DIR" \
                        -p "$DEPLOY_PROJECT" \
                        -f "$WORKSPACE/$APP_DIR/generated/compose.yaml" \
                        config --quiet

                    echo "Docker Compose validation successful"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    export IMAGE_TAG="build-${BUILD_NUMBER}"
                    export APP_IMAGE="${APP_NAME}:${IMAGE_TAG}"

                    docker build \
                        -f "$APP_DIR/generated/Dockerfile" \
                        -t "$APP_IMAGE" \
                        "$APP_DIR"

                    echo "Image built: $APP_IMAGE"
                '''
            }
        }

        stage('Export Docker Image') {
            steps {
                sh '''
                    export IMAGE_TAG="build-${BUILD_NUMBER}"
                    export APP_IMAGE="${APP_NAME}:${IMAGE_TAG}"
                    export ARCHIVE="/tmp/${APP_NAME}-${IMAGE_TAG}.tar"

                    docker save -o "$ARCHIVE" "$APP_IMAGE"

                    ls -lh "$ARCHIVE"
                '''
            }
        }

        stage('Transfer Artifacts to EC2') {
            steps {
                sh '''
                    export IMAGE_TAG="build-${BUILD_NUMBER}"
                    export REMOTE_DIR="${REMOTE_BASE}/${IMAGE_TAG}"
                    export ARCHIVE="/tmp/${APP_NAME}-${IMAGE_TAG}.tar"

                    ssh -i "$SSH_KEY" -o BatchMode=yes \
                        "$EC2_USER@$EC2_HOST" \
                        "mkdir -p '$REMOTE_DIR/generated'"

                    scp -i "$SSH_KEY" \
                        "$ARCHIVE" \
                        "$EC2_USER@$EC2_HOST:$REMOTE_DIR/application.tar"

                    scp -i "$SSH_KEY" \
                        "$APP_DIR/generated/compose.yaml" \
                        "$EC2_USER@$EC2_HOST:$REMOTE_DIR/compose.yaml"

                    scp -i "$SSH_KEY" \
                        "$APP_DIR/generated/nginx.conf" \
                        "$EC2_USER@$EC2_HOST:$REMOTE_DIR/generated/nginx.conf"

                    echo "All deployment artifacts transferred"
                '''
            }
        }

        stage('Deploy Candidate on EC2') {
            steps {
                sh '''
                    export IMAGE_TAG="build-${BUILD_NUMBER}"
                    export APP_IMAGE="${APP_NAME}:${IMAGE_TAG}"
                    export REMOTE_DIR="${REMOTE_BASE}/${IMAGE_TAG}"

                    ssh -i "$SSH_KEY" -o BatchMode=yes \
                        "$EC2_USER@$EC2_HOST" \
                        "sudo docker load -i '$REMOTE_DIR/application.tar' &&
                         sudo env APP_IMAGE='$APP_IMAGE' DEPLOY_PORT=7001 \
                         docker compose \
                         --project-directory '$REMOTE_DIR' \
                         -p '$DEPLOY_PROJECT' \
                         -f '$REMOTE_DIR/compose.yaml' \
                         up -d --remove-orphans"
                '''
            }
        }

        stage('Candidate Health Check') {
    steps {
        sh '''
            export IMAGE_TAG="build-${BUILD_NUMBER}"
            export REMOTE_DIR="${REMOTE_BASE}/${IMAGE_TAG}"

            ssh -i "$SSH_KEY" -o BatchMode=yes \
                "$EC2_USER@$EC2_HOST" "bash -s" "$REMOTE_DIR" <<'REMOTE_SCRIPT'

            REMOTE_DIR="$1"

            echo "Checking candidate application health..."

            for attempt in $(seq 1 30); do
                if curl --fail --silent http://127.0.0.1:7001/health; then
                    echo "Candidate is healthy!"
                    exit 0
                fi

                echo "Waiting for candidate..."
                sleep 3
            done

            echo "Candidate health check failed."

            sudo docker compose \
                -p automated-devops \
                -f "$REMOTE_DIR/compose.yaml" \
                logs

            exit 1

REMOTE_SCRIPT
            '''
           }
       }

        stage('Production Cutover with Rollback') {
            steps {
                sh '''
                    export IMAGE_TAG="build-${BUILD_NUMBER}"
                    export APP_IMAGE="${APP_NAME}:${IMAGE_TAG}"
                    export REMOTE_DIR="${REMOTE_BASE}/${IMAGE_TAG}"

                    ssh -i "$SSH_KEY" -o BatchMode=yes "$EC2_USER@$EC2_HOST" \
                        "bash -s" "$REMOTE_DIR" "$APP_IMAGE" "$DEPLOY_PROJECT" <<'REMOTE_SCRIPT'
                    REMOTE_DIR="$1"
                    APP_IMAGE="$2"
                    DEPLOY_PROJECT="$3"

                    OLD_PROJECT="build-test"
                    OLD_COMPOSE="/opt/automated-devops/releases/build-test/compose.yaml"
                    NEW_COMPOSE="$REMOTE_DIR/compose.yaml"

                    echo "Stopping old application..."
                    sudo docker compose -p "$OLD_PROJECT" -f "$OLD_COMPOSE" down

                    echo "Starting new production application..."
                    if ! sudo env APP_IMAGE="$APP_IMAGE" DEPLOY_PORT=80 \
                        docker compose --project-directory "$REMOTE_DIR" \
                        -p "$DEPLOY_PROJECT" -f "$NEW_COMPOSE" up -d --remove-orphans
                    then
                        echo "Cutover failed. Restoring old application..."
                        sudo docker compose -p "$DEPLOY_PROJECT" -f "$NEW_COMPOSE" down || true
                        sudo docker compose -p "$OLD_PROJECT" -f "$OLD_COMPOSE" up -d
                        exit 1
                    fi

                    echo "Checking production health..."
                    for attempt in $(seq 1 30); do
                        if curl --fail --silent http://127.0.0.1/health; then
                            echo "Production deployment successful!"
                            exit 0
                        fi
                        echo "Waiting for production application..."
                        sleep 3
                    done

                    echo "Health check failed. Rolling back..."
                    sudo docker compose -p "$DEPLOY_PROJECT" -f "$NEW_COMPOSE" logs || true
                    sudo docker compose -p "$DEPLOY_PROJECT" -f "$NEW_COMPOSE" down || true
                    sudo docker compose -p "$OLD_PROJECT" -f "$OLD_COMPOSE" up -d
                    exit 1
REMOTE_SCRIPT
                '''
            }
        }

    }

    post {
        success {
            echo 'EC2 deployment completed successfully!'
        }

        failure {
            echo 'Deployment failed. Check Jenkins console output.'
        }

        always {
            sh '''
                rm -f "/tmp/${APP_NAME}-build-${BUILD_NUMBER}.tar"
            '''
        }
    }
}
