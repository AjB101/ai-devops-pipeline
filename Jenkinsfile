pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'docker build -t ai-app .'
            }
        }

        stage('Test') {
            steps {
                sh 'echo Running tests...'
            }
        }

        stage('Deploy') {
            steps {
                sh 'echo Deploying app...'
            }
        }
    }
}