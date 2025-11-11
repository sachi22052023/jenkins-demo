pipeline {
    agent any

    environment {
        IMAGE_NAME = "jenkins-demo"
        CONTAINER_NAME = "jenkins-demo-container"
    }

    stages {
        stage('Checkout') {
            steps {
                sh 'git remote set-url origin https://github.com/sachi22052023/jenkins-demo.git || true'
                git branch: 'main', url: 'https://github.com/sachi22052023/jenkins-demo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'ls -l' // ✅ confirm Dockerfile exists
                sh 'docker build -t ${IMAGE_NAME}:latest .'
            }
        }

        stage('Deploy Container') {
            steps {
                script {
                    sh '''
                    if [ $(docker ps -q -f name=${CONTAINER_NAME}) ]; then
                        docker stop ${CONTAINER_NAME}
                        docker rm ${CONTAINER_NAME}
                    fi
                    docker run -d --name ${CONTAINER_NAME} -p 3000:3000 ${IMAGE_NAME}:latest
                    '''
                }
            }
        }
    }

    post {
        always {
            echo "✅ Pipeline finished!"
        }
    }
}
