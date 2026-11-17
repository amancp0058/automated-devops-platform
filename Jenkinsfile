pipeline {

    agent any

    options {
        timestamps()
        skipDefaultCheckout(true)
    }

    environment {
        APP_REPO = 'https://github.com/amancp0058/devops-demo-flask.git'
        APP_BRANCH = 'dev1'
        APP_DIR = 'app-source'

        COMPOSE_PROJECT = 'demo-dev1'
        DEPLOY_PORT = '7001'

        HEALTH_URL = 'http://127.0.0.1:7001/health'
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
                echo 'Checking out developer application'

                dir('app-source') {
                    git branch: "${APP_BRANCH}",
                        credentialsId: 'github-pat',
                        url: "${APP_REPO}"
                }
            }
        }

        stage('Validate Application') {
            steps {
                sh '''
                    test -f app-source/app.py
                    test -f app-source/requirements.txt

                    echo "Application files verified"
                '''
            }
        }

        stage('Analyze Application') {
            steps {
                sh '''
                    python3 --version

                    python3 generator/universal_generate.py app-source

                    echo "Application analysis completed"
                '''
            }
        }

        stage('Generate Infrastructure') {
            steps {
                sh '''
                    python3 generator/infrastructure_builder.py app-source

                    echo "Infrastructure generated"
                '''
            }
        }

        stage('Validate Docker Compose') {
            steps {
                sh '''
                    export DEPLOY_PORT="$DEPLOY_PORT"

                    docker compose \
                        --project-directory "$WORKSPACE/app-source" \
                        -p "$COMPOSE_PROJECT" \
                        -f "$WORKSPACE/app-source/generated/compose.yaml" \
                        config --quiet

                    echo "Docker Compose configuration is valid"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    export DEPLOY_PORT="$DEPLOY_PORT"

                    docker compose \
                        --project-directory "$WORKSPACE/app-source" \
                        -p "$COMPOSE_PROJECT" \
                        -f "$WORKSPACE/app-source/generated/compose.yaml" \
                        build
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    export DEPLOY_PORT="$DEPLOY_PORT"

                    docker compose \
                        --project-directory "$WORKSPACE/app-source" \
                        -p "$COMPOSE_PROJECT" \
                        -f "$WORKSPACE/app-source/generated/compose.yaml" \
                        up -d
                '''
            }
        }

        stage('Health Check') {
            steps {
                sh '''
                    for attempt in $(seq 1 30)
                    do
                        if curl --fail --silent "$HEALTH_URL"
                        then
                            echo "Application is healthy!"
                            exit 0
                        fi

                        echo "Waiting for application..."
                        sleep 3
                    done

                    echo "Health check failed!"

                    docker compose \
                        --project-directory "$WORKSPACE/app-source" \
                        -p "$COMPOSE_PROJECT" \
                        -f "$WORKSPACE/app-source/generated/compose.yaml" \
                        logs

                    exit 1
                '''
            }
        }
    }

    post {

        success {
            echo 'Automated deployment completed successfully!'
            echo 'Application URL: http://localhost:7001'
        }

        failure {
            echo 'Deployment failed. Check Jenkins console output.'
        }
    }
}
