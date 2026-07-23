pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t company-website:v1 .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker stop company-container || true'
            }
        }

        stage('Remove Old Container') {
            steps {
                sh 'docker rm company-container || true'
            }
        }

        stage('Run New Container') {
            steps {
                sh 'docker run -d --name company-container -p 8080:80 company-website:v1'
            }
        }
    }
}
