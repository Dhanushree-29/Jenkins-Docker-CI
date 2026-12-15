pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/Dhanushree-29/Jenkins-Docker-CI'
            }
        }

        stage('Python Version') {
            steps {
                bat '''
                "C:/Users/STUDENT/AppData/Local/Programs/Python/Python313/python.exe" --version
                '''
            }
        }

        stage('Run Python Script') {
            steps {
                bat '''
                "C:/Users/STUDENT/AppData/Local/Programs/Python/Python313/python.exe" app.py
                '''
            }
        }
    }
}
