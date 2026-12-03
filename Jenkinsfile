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
                sh 'docker --version'
            }
        }
        stage('Build Image') {
            steps {
                sh 'docker build -t my-docker-project .'
            }
        }
        stage('List Image') {
            steps {
                sh 'docker images my-web-app'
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
