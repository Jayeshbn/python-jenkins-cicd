
pipeline {
    agent { label 'built-in' }

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t python-jenkins-cicd:${BUILD_NUMBER} .'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'docker run --rm python-jenkins-cicd:${BUILD_NUMBER} python -m pytest -v'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    sh '''
                        set -eu
                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        echo "$DOCKERHUB_TOKEN" | docker login \
                            -u "$DOCKERHUB_USER" --password-stdin

                        docker tag python-jenkins-cicd:${BUILD_NUMBER} \
                            "$DOCKERHUB_USER/python-jenkins-cicd:latest"

                        docker tag python-jenkins-cicd:${BUILD_NUMBER} \
                            "$DOCKERHUB_USER/python-jenkins-cicd:${BUILD_NUMBER}"

                        docker push "$DOCKERHUB_USER/python-jenkins-cicd:latest"
                        docker push "$DOCKERHUB_USER/python-jenkins-cicd:${BUILD_NUMBER}"
                    '''
                }
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    set -eu
                    docker pull jayeshbn/python-jenkins-cicd:latest
                    docker rm -f python-web-app || true

                    docker run -d \
                        --name python-web-app \
                        --restart unless-stopped \
                        -p 5000:5000 \
                        jayeshbn/python-jenkins-cicd:latest
                '''
            }
        }

        stage('Health Check') {
            steps {
                sh '''
                    set -eu

                    for i in $(seq 1 15); do
                        if docker exec python-web-app python -c \
                            "import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/health').read().decode())"
                        then
                            exit 0
                        fi
                        sleep 2
                    done

                    docker logs python-web-app
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }
        failure {
            echo 'CI/CD Pipeline failed. Check the console output.'
        }
    }
}
