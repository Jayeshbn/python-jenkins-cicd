
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t python-jenkins-cicd:v1 .'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'docker run --rm python-jenkins-cicd:v1 python -m pytest -v'
            }
        }

        stage('Verify Application') {
            steps {
                sh 'docker run --rm python-jenkins-cicd:v1'
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline completed successfully!'
        }

        failure {
            echo 'CI Pipeline failed. Check the console output.'
        }
    }
}
