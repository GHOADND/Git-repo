pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Check Docker') {
            steps {
                bat 'docker --version'
            }
        }
        stage('Build Image') {
            steps {
                bat 'docker build -t my-docker-project .'
            }
        }
        stage('List Image') {
            steps {
                bat 'docker images my-web-app'
            }
        }
    }
    post {
        success {
            echo 'Docker image built successfully.'
        }
        failure {
            echo 'Pipeline failed. Check the stage logs.'
        }
    }
}
