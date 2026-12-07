pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'sohamburhan'
        IMAGE_NAME = 'python-lab-app'
        CONTAINER_NAME = 'jenkins-python-lab-app'
        APP_PORT = '8000'
        DOCKERHUB_CREDS = credentials('dockerhub-credentials-id')
    }

    stages {
        stage('GitHub Source Code Checkout') {
            steps {
                git branch: 'master', url: 'https://github.com/SOHAM774-CODER/Devops_lab_assignment.git'
            }
        }

        stage('Python Code Validation') {
            steps {
                sh '''
                    python3 -m py_compile app.py test_app.py
                    python3 -c "from test_app import test_status_message; test_status_message(); print('Tests passed')"
                '''
            }
        }

        stage('Docker Image Build') {
            steps {
                sh "docker build -t ${DOCKERHUB_USER}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${DOCKERHUB_USER}/${IMAGE_NAME}:latest ."
            }
        }

        stage('Docker Image Push to Docker Hub') {
            steps {
                sh '''
                    echo "$DOCKERHUB_CREDS_PSW" | docker login -u "$DOCKERHUB_CREDS_USR" --password-stdin
                    docker push ${DOCKERHUB_USER}/${IMAGE_NAME}:${BUILD_NUMBER}
                    docker push ${DOCKERHUB_USER}/${IMAGE_NAME}:latest
                '''
            }
        }

        stage('Application Deployment') {
            steps {
                sh '''
                    docker rm -f ${CONTAINER_NAME} || true
                    docker run -d --name ${CONTAINER_NAME} -p ${APP_PORT}:8000 ${DOCKERHUB_USER}/${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Build Verification') {
            steps {
                sh '''
                    sleep 2
                    docker ps --filter "name=${CONTAINER_NAME}" --format "{{.Names}} {{.Status}}"
                    curl -sf http://localhost:${APP_PORT} | grep -q "Service healthy"
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
