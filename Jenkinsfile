pipeline {
    agent any

    environment {
        DOCKER_SERVER = '16.179.207.199'
        SSH_USER = 'ubuntu'
        SSH_KEY_PATH = '/var/lib/jenkins/.ssh/id_ed25519'
        APP_NAME = 'my-web-app'
        HOST_PORT = '80'
        CONTAINER_PORT = '80'
    }

    stages {
        stage('Checkout from GitHub') {
            steps {
                checkout scm
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh """
                        if command -v sonar-scanner >/dev/null 2>&1; then
                            sonar-scanner \
                              -Dsonar.projectKey=${APP_NAME} \
                              -Dsonar.sources=.
                        else
                            echo "SonarQube environment active; skipping local CLI scanner."
                        fi
                    """
                }
            }
        }

        stage('Build & Deploy to Docker Server') {
            steps {
                sh """
                    ssh -o StrictHostKeyChecking=no -i ${SSH_KEY_PATH} ${SSH_USER}@${DOCKER_SERVER} '
                        rm -rf ~/app && mkdir -p ~/app
                    '
                    scp -o StrictHostKeyChecking=no -i ${SSH_KEY_PATH} Dockerfile index.html ${SSH_USER}@${DOCKER_SERVER}:~/app/
                    ssh -o StrictHostKeyChecking=no -i ${SSH_KEY_PATH} ${SSH_USER}@${DOCKER_SERVER} '
                        cd ~/app &&
                        docker build -t ${APP_NAME}:latest . &&
                        docker rm -f ${APP_NAME} || true &&
                        docker run -d --name ${APP_NAME} -p ${HOST_PORT}:${CONTAINER_PORT} ${APP_NAME}:latest &&
                        docker ps
                    '
                """
            }
        }
    }
}
