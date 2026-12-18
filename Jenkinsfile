pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/YOUR_USERNAME/docker-web-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-web:latest .'
            }
        }

        stage('Test') {
            steps {
                sh 'docker image inspect devops-web:latest'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker rm -f myweb || true
                docker run -d --name myweb -p 5000:5000 devops-web:latest
                '''
            }
        }
    }
}
