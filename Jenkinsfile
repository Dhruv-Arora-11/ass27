pipeline {
    agent any

    environment {
        DOCKER_COMPOSE = 'docker-compose'
    }

    stages {

        stage('Environment Check') {
            steps {
                bat 'docker --version'
                bat 'docker-compose --version'
            }
        }

        stage('Checkout') {
            steps {
                echo 'Checking out code...'
            }
        }

        stage('Build and Deploy') {
            steps {
                script {

                    echo 'Stopping old containers...'
                    bat "${DOCKER_COMPOSE} down --remove-orphans"

                    echo 'Starting containers...'
                    bat "${DOCKER_COMPOSE} up -d"

                }
            }
        }

        stage('Verify Running Containers') {
            steps {
                script {
                    echo 'Checking running containers...'
                    bat 'docker ps'
                }
            }
        }
    }

    post {

        always {
            echo 'Pipeline completed.'
        }

        success {
            echo 'Deployment successful!'
        }

        failure {
            echo 'Deployment failed. Check logs.'
        }
    }
}