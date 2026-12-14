
pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t anamikavijayan/nginx-app:latest .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push anamikavijayan/nginx-app:latest
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    docker pull anamikavijayan/nginx-app:latest

                    docker rm -f nginx-container || true

                    docker run -d \
                        --name nginx-container \
                        --restart unless-stopped \
                        -p 8081:80 \
                        anamikavijayan/nginx-app:latest
                '''
            }
        }
    }
}
