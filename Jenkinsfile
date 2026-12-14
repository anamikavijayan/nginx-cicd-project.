
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/anamikavijayan/nginx-cicd-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t anamikavijayan/nginx-app:latest .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh 'docker rm -f nginx-container || true'
                sh 'docker run -d --restart unless-stopped --name nginx-container -p 8080:80 anamikavijayan/nginx-app:latest'
            }
        }
    }
}
