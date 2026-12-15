
pipeline {
    agent { label 'built-in' }


    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }


	stage('Diagnose Environment') {
    steps {
        sh '''
            echo "=== HOSTNAME ==="
            hostname

            echo "=== CURRENT DIRECTORY ==="
            pwd

            echo "=== OPERATING SYSTEM ==="
            cat /etc/os-release

            echo "=== USER ==="
            whoami

            echo "=== DOCKER LOCATION ==="
            command -v docker || true

            echo "=== FILESYSTEM ==="
            ls -ld /usr/bin
            ls -l /usr/bin/docker || true
        '''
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
