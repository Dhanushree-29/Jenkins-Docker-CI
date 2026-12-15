
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Dhanushree-29/Jenkins-Docker-CI.git'
            }
        }

        stage('Check Python') {
            steps {
                bat 'python --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'python -m pip install --upgrade pip'
                bat 'python -m pip install -r requirements.txt'
            }
        }

        stage('Run Python Script') {
            steps {
                bat 'python app.py'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t my-python-app:latest .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                bat 'docker images my-python-app'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
            echo 'Docker image my-python-app:latest created.'
        }

        failure {
            echo 'Pipeline failed. Please check the Jenkins console output.'
        }

        always {
            echo 'Jenkins pipeline execution finished.'
        }
    }
}
