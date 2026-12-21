
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'bsafe-healthcare'
        CONTAINER_NAME = 'bsafe-app'
        DOCKERHUB_USER = 'YOUR_DOCKERHUB_USERNAME'
        IMAGE_TAG = 'latest'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t $DOCKERHUB_USER/$IMAGE_NAME:$IMAGE_TAG .
                '''
            }
        }

        stage('Automated Testing') {
            steps {
                sh '''
                    docker run --rm \
                    -v "$WORKSPACE:/reports"stage('Automated Testing') {
    steps {
        sh '''
            docker run --rm \
            -v "$WORKSPACE:/reports" \
            $DOCKERHUB_USER/$IMAGE_NAME:$IMAGE_TAG \
             pytest -v --junitxml=/reports/test-results.xml
             '''
            }
            post {
                always {
                    junit allowEmptyResults: true,
                          testResults: 'test-results.xml'
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DH_USER',
                        passwordVariable: 'DH_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DH_TOKEN" | docker login \
                        -u "$DH_USER" --password-stdin

                        docker push \
                        $DOCKERHUB_USER/$IMAGE_NAME:$IMAGE_TAG

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker rm -f $CONTAINER_NAME || true

                    docker run -d \
                    --name $CONTAINER_NAME \
                    --restart unless-stopped \
                    -p 80:5000 \
                    $DOCKERHUB_USER/$IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Cleanup') {
            steps {
                sh '''
                    docker container prune -f
                '''
            }
        }
    }

    post {
        always {
            echo 'B-Safe CI/CD Pipeline execution completed.'
        }
    }
}
