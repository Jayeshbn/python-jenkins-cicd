pipeline {
	agent any {

	stages {
		stage('Chechkout') {
			steps {
				echo 'Soucre code checked out from github'
				}
		}

	
		stage('build docker iamge') {
			steps {
				sh 'docker build -t python-jenkins-cicd:v1 .'
				}
		}

		stage('run tests') {
			steps {
				sh 'docker run --rm python-jenkins-cicd:v1 python -m pytest -v'
				}
		}

		stage('verify application') {
			steps {
				sh 'docker run --rm python-jenkins-cicd:v1'
				}
		}
	}


	post {
		success {
			echo 'ci pipeline completed successfully!'
        }

        failure {
            echo 'CI Pipeline failed. Check the console output.'
        }
    }
} 
