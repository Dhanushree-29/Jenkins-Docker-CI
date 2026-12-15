
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Dhanushree-29/Jenkins-Docker-CI'
            }
        }

        stage('Check Python') {
            steps {
                bat 'python --version'
            }
        }

        stage('Install Dependencies') {
            steps {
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
                bat 'docker build -t my-python-app .'
            }
        }
    }
}
