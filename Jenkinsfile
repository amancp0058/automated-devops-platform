pipeline {
    agent any

    options {
        timestamps()
        skipDefaultCheckout(true)
    }

    environment {
        APP_REPO = 'https://github.com/amancp0058/devops-demo-flask.git'
        APP_DIR = 'app-source'

        EC2_HOST = '16.171.182.218'
        EC2_USER = 'ubuntu'
        SSH_KEY = '/var/lib/jenkins/.ssh/automated-devops-server.pem'

        REMOTE_BASE = '/opt/automated-devops/releases'
        APP_NAME = 'automated-devops-app'
    }

    stages {

        stage('Initialize Deployment') {
            steps {
                script {
                    def branch = env.BRANCH_NAME

                    if (!branch) {
                        error('BRANCH_NAME is missing. Run this pipeline as a Multibranch Pipeline.')
                    }

                    def slugBase = branch.toLowerCase()
                            .replaceAll('[^a-z0-9_-]', '-')
                            .take(40)

                    def branchHash
                    withEnv(["BRANCH_TO_HASH=${branch}"]) {
                        branchHash = sh(
                            script: 'printf %s "$BRANCH_TO_HASH" | sha256sum | cut -c1-10',
                            returnStdout: true
                        ).trim()
                    }

                    def slug = "${slugBase}-${branchHash}"

                    def appBranch
                    def port
                    def production = branch == 'main'

                    if (branch == 'main') {
                        appBranch = 'dev1'
                        port = 80
                    } else if (branch == 'test-new-app') {
                        appBranch = 'dev2'
                        port = 7002
                    } else if (branch == 'dev3') {
                        appBranch = 'dev3'
                        port = 7003
                    } else if (branch == 'dev4') {
                        appBranch = 'dev4'
                        port = 7004
                    } else {
                        appBranch = branch
                        port = 7100 + Math.floorMod(branch.hashCode(), 800)
                    }

                    env.SAFE_BRANCH = slug
                    env.APP_BRANCH = appBranch
                    env.DEPLOY_PORT = port.toString()
                    env.IS_PRODUCTION = production.toString()
                    env.DEPLOY_PROJECT = "adp-${slug}"
                    env.IMAGE_TAG = "${slug}-build-${env.BUILD_NUMBER}"
                    env.APP_IMAGE = "${env.APP_NAME}:${env.IMAGE_TAG}"
                    env.REMOTE_DIR = "${env.REMOTE_BASE}/${env.IMAGE_TAG}"
                    env.ARCHIVE = "/tmp/${env.APP_NAME}-${env.IMAGE_TAG}.tar"

                    echo "Platform branch: ${branch}"
                    echo "Application branch: ${appBranch}"
                    echo "Deployment port: ${port}"
                    echo "Production: ${production}"
                    echo "Docker project: ${env.DEPLOY_PROJECT}"
                    echo "Docker image: ${env.APP_IMAGE}"
                }
            }
        }

        stage('Checkout Platform') {
            steps {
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
                    export APP_IMAGE="$APP_IMAGE"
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
                    docker save -o "$ARCHIVE" "$APP_IMAGE"
                    ls -lh "$ARCHIVE"
                '''
            }
        }

        stage('Transfer Artifacts to EC2') {
            steps {
                sh '''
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

                    echo "Artifacts transferred successfully"
                '''
            }
        }

        stage('Load Docker Image on EC2') {
            steps {
                sh '''
                    ssh -i "$SSH_KEY" -o BatchMode=yes \
                        "$EC2_USER@$EC2_HOST" \
                        "sudo docker load -i '$REMOTE_DIR/application.tar'"
                '''
            }
        }

        stage('Deploy Production Candidate') {
            when {
                expression { env.IS_PRODUCTION == 'true' }
            }
            steps {
                sh '''
                    CANDIDATE_PROJECT="adp-production-candidate"

                    ssh -i "$SSH_KEY" -o BatchMode=yes \
                        "$EC2_USER@$EC2_HOST" \
                        "bash -s" "$REMOTE_DIR" "$APP_IMAGE" "$CANDIDATE_PROJECT" <<'REMOTE_SCRIPT'

                    REMOTE_DIR="$1"
                    APP_IMAGE="$2"
                    PROJECT="$3"

                    if sudo ss -ltnH "sport = :7001" | grep -q .; then
                        if ! sudo docker ps \
                            --filter "publish=7001" \
                            --filter "label=com.docker.compose.project=$PROJECT" \
                            --format '{{.Names}}' | grep -q .; then
                            echo "Port 7001 is occupied by another service."
                            exit 1
                        fi
                    fi

                    sudo env APP_IMAGE="$APP_IMAGE" DEPLOY_PORT=7001 \
                        docker compose \
                        --project-directory "$REMOTE_DIR" \
                        -p "$PROJECT" \
                        -f "$REMOTE_DIR/compose.yaml" \
                        up -d --remove-orphans

REMOTE_SCRIPT
                '''
            }
        }

        stage('Production Candidate Health Check') {
            when {
                expression { env.IS_PRODUCTION == 'true' }
            }
            steps {
                sh '''
                    ssh -i "$SSH_KEY" -o BatchMode=yes \
                        "$EC2_USER@$EC2_HOST" "bash -s" <<'REMOTE_SCRIPT'

                    for attempt in $(seq 1 30); do
                        if curl --fail --silent http://127.0.0.1:7001/health; then
                            echo "Production candidate is healthy"
                            exit 0
                        fi

                        echo "Waiting for candidate..."
                        sleep 3
                    done

                    echo "Production candidate health check failed"
                    exit 1

REMOTE_SCRIPT
                '''
            }
        }

        stage('Stop Production Candidate') {
            when {
                expression { env.IS_PRODUCTION == 'true' }
            }
            steps {
                sh '''
                    ssh -i "$SSH_KEY" -o BatchMode=yes \
                        "$EC2_USER@$EC2_HOST" \
                        "sudo env APP_IMAGE='$APP_IMAGE' DEPLOY_PORT=7001 docker compose \
                        --project-directory '$REMOTE_DIR' \
                        -p adp-production-candidate \
                        -f '$REMOTE_DIR/compose.yaml' down"
                '''
            }
        }

        stage('Deploy Test Branch') {
            when {
                expression { env.IS_PRODUCTION != 'true' }
            }
            steps {
                sh '''
                    ssh -i "$SSH_KEY" -o BatchMode=yes \
                        "$EC2_USER@$EC2_HOST" \
                        "bash -s" "$REMOTE_DIR" "$APP_IMAGE" "$DEPLOY_PORT" "$DEPLOY_PROJECT" <<'REMOTE_SCRIPT'

                    REMOTE_DIR="$1"
                    APP_IMAGE="$2"
                    DEPLOY_PORT="$3"
                    PROJECT="$4"

                    echo "Deploying isolated test environment"
                    echo "Project: $PROJECT"
                    echo "Port: $DEPLOY_PORT"

                    if sudo ss -ltnH "sport = :$DEPLOY_PORT" | grep -q .; then
                        if ! sudo docker ps \
                            --filter "publish=$DEPLOY_PORT" \
                            --filter "label=com.docker.compose.project=$PROJECT" \
                            --format '{{.Names}}' | grep -q .; then
                            echo "Port $DEPLOY_PORT is occupied by another service."
                            exit 1
                        fi
                    fi

                    sudo env APP_IMAGE="$APP_IMAGE" DEPLOY_PORT="$DEPLOY_PORT" \
                        docker compose \
                        --project-directory "$REMOTE_DIR" \
                        -p "$PROJECT" \
                        -f "$REMOTE_DIR/compose.yaml" \
                        up -d --remove-orphans

REMOTE_SCRIPT
                '''
            }
        }

        stage('Test Branch Health Check') {
            when {
                expression { env.IS_PRODUCTION != 'true' }
            }
            steps {
                sh '''
                    ssh -i "$SSH_KEY" -o BatchMode=yes \
                        "$EC2_USER@$EC2_HOST" \
                        "bash -s" "$DEPLOY_PORT" "$DEPLOY_PROJECT" "$REMOTE_DIR" "$APP_IMAGE" <<'REMOTE_SCRIPT'

                    PORT="$1"
                    PROJECT="$2"
                    REMOTE_DIR="$3"
                    APP_IMAGE="$4"

                    for attempt in $(seq 1 30); do
                        if curl --fail --silent "http://127.0.0.1:$PORT/health"; then
                            echo
                            echo "Test deployment successful!"
                            exit 0
                        fi

                        echo "Waiting for application..."
                        sleep 3
                    done

                    echo "Test deployment health check failed"

                    sudo env APP_IMAGE="$APP_IMAGE" DEPLOY_PORT="$PORT" docker compose \
                        --project-directory "$REMOTE_DIR" \
                        -p "$PROJECT" \
                        -f "$REMOTE_DIR/compose.yaml" logs

                    exit 1

REMOTE_SCRIPT
                '''
            }
        }

        stage('Production Cutover with Rollback') {
            when {
                expression { env.IS_PRODUCTION == 'true' }
            }
            steps {
                sh '''
                    ssh -i "$SSH_KEY" -o BatchMode=yes \
                        "$EC2_USER@$EC2_HOST" \
                        "bash -s" "$REMOTE_DIR" "$APP_IMAGE" <<'REMOTE_SCRIPT'

                    REMOTE_DIR="$1"
                    APP_IMAGE="$2"
                    PROJECT="automated-devops"
                    NEW_COMPOSE="$REMOTE_DIR/compose.yaml"

                    echo "Discovering current production deployment..."

                    OLD_CONTAINER=$(sudo docker ps \
                        --filter "label=com.docker.compose.project=$PROJECT" \
                        --filter "label=com.docker.compose.service=app" \
                        --format '{{.ID}}' | head -n 1)

                    if [ -z "$OLD_CONTAINER" ]; then
                        echo "Cannot identify existing production container."
                        echo "Aborting cutover to protect production."
                        exit 1
                    fi

                    OLD_IMAGE=$(sudo docker inspect \
                        --format '{{.Config.Image}}' "$OLD_CONTAINER")

                    OLD_WORKDIR=$(sudo docker inspect \
                        --format '{{index .Config.Labels "com.docker.compose.project.working_dir"}}' \
                        "$OLD_CONTAINER")

                    OLD_COMPOSE=$(sudo docker inspect \
                        --format '{{index .Config.Labels "com.docker.compose.project.config_files"}}' \
                        "$OLD_CONTAINER")

                    echo "Previous production image: $OLD_IMAGE"
                    echo "Previous working directory: $OLD_WORKDIR"
                    echo "Previous Compose file: $OLD_COMPOSE"

                    if [ -z "$OLD_IMAGE" ] || [ -z "$OLD_WORKDIR" ] || [ ! -f "$OLD_COMPOSE" ]; then
                        echo "Previous production configuration is unavailable."
                        echo "Aborting to protect production."
                        exit 1
                    fi

                    rollback() {
                        echo "Restoring previous production deployment..."

                        if ! sudo env APP_IMAGE="$OLD_IMAGE" DEPLOY_PORT=80 \
                            docker compose \
                            --project-directory "$OLD_WORKDIR" \
                            -p "$PROJECT" \
                            -f "$OLD_COMPOSE" \
                            up -d --remove-orphans; then
                            echo "CRITICAL: Rollback Compose command failed."
                            return 1
                        fi

                        for attempt in $(seq 1 30); do
                            if curl --fail --silent http://127.0.0.1/health; then
                                echo
                                echo "Previous production deployment restored successfully."
                                return 0
                            fi
                            echo "Waiting for previous production application..."
                            sleep 3
                        done

                        echo "CRITICAL: Previous production deployment did not become healthy."
                        return 1
                    }

                    echo "Starting production cutover..."

                    if ! sudo env APP_IMAGE="$APP_IMAGE" DEPLOY_PORT=80 \
                        docker compose \
                        --project-directory "$REMOTE_DIR" \
                        -p "$PROJECT" \
                        -f "$NEW_COMPOSE" \
                        up -d --remove-orphans; then

                        echo "Production cutover failed"
                        if ! rollback; then
                            echo "CRITICAL: Automatic rollback failed. Manual investigation required."
                            exit 2
                        fi
                        exit 1
                    fi

                    echo "Checking production health..."

                    for attempt in $(seq 1 30); do
                        if curl --fail --silent http://127.0.0.1/health; then
                            echo
                            echo "Production deployment successful!"
                            exit 0
                        fi

                        echo "Waiting for production application..."
                        sleep 3
                    done

                    echo "Production health check failed"

                    sudo env APP_IMAGE="$APP_IMAGE" DEPLOY_PORT=80 docker compose \
                        --project-directory "$REMOTE_DIR" \
                        -p "$PROJECT" \
                        -f "$NEW_COMPOSE" logs || true

                    if ! rollback; then
                        echo "CRITICAL: Automatic rollback failed. Manual investigation required."
                        exit 2
                    fi
                    exit 1

REMOTE_SCRIPT
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment completed successfully!'
        }

        failure {
            echo 'Deployment failed. Check Jenkins console output.'
        }

        always {
            sh '''
                # Fallback cleanup for the production candidate.
                if [ "${IS_PRODUCTION:-false}" = "true" ] && \
                   [ -n "${REMOTE_DIR:-}" ] && \
                   [ -n "${APP_IMAGE:-}" ]; then

                    echo "Attempting fallback cleanup of production candidate..."

                    ssh -i "$SSH_KEY" \
                        -o StrictHostKeyChecking=no \
                        -o BatchMode=yes \
                        "$EC2_USER@$EC2_HOST" \
                        "sudo env APP_IMAGE='$APP_IMAGE' DEPLOY_PORT=7001 docker compose --project-directory '$REMOTE_DIR' -p adp-production-candidate -f '$REMOTE_DIR/compose.yaml' down" \
                        || echo "WARNING: Fallback candidate cleanup failed. Check the EC2 host."
                fi

                # Always remove the local exported image archive.
                if [ -n "${ARCHIVE:-}" ]; then
                    rm -f "$ARCHIVE"
                fi
            '''
        }
    }
}
