pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-southeast-1'
        AWS_ACCOUNT_ID = sh(script: 'aws sts get-caller-identity --query Account --output text', returnStdout: true).trim()
        ECR_BACKEND_REPO = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/sd4400-dev-backend"
        ECR_FRONTEND_REPO = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/sd4400-dev-frontend"
        GIT_COMMIT_SHORT = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
        IMAGE_TAG = "${GIT_COMMIT_SHORT}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.BRANCH_NAME = env.GIT_BRANCH.replaceAll('origin/', '')
                }
            }
        }

        stage('Login to ECR') {
            steps {
                script {
                    sh """
                        aws ecr get-login-password --region ${AWS_REGION} | \
                        docker login --username AWS --password-stdin ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com
                    """
                }
            }
        }

        stage('Build Backend Image') {
            steps {
                dir('src/backend') {
                    script {
                        sh """
                            docker build -t ${ECR_BACKEND_REPO}:${IMAGE_TAG} .
                            docker tag ${ECR_BACKEND_REPO}:${IMAGE_TAG} ${ECR_BACKEND_REPO}:latest
                        """
                    }
                }
            }
        }

        stage('Build Frontend Image') {
            steps {
                dir('src/frontend') {
                    script {
                        sh """
                            docker build -t ${ECR_FRONTEND_REPO}:${IMAGE_TAG} .
                            docker tag ${ECR_FRONTEND_REPO}:${IMAGE_TAG} ${ECR_FRONTEND_REPO}:latest
                        """
                    }
                }
            }
        }

        stage('Push Backend Image to ECR') {
            steps {
                script {
                    sh """
                        docker push ${ECR_BACKEND_REPO}:${IMAGE_TAG}
                        docker push ${ECR_BACKEND_REPO}:latest
                    """
                }
            }
        }

        stage('Push Frontend Image to ECR') {
            steps {
                script {
                    sh """
                        docker push ${ECR_FRONTEND_REPO}:${IMAGE_TAG}
                        docker push ${ECR_FRONTEND_REPO}:latest
                    """
                }
            }
        }

        stage('Notify Argo CD') {
            steps {
                echo 'Images pushed to ECR. Argo CD Image Updater will automatically detect the new image and update the deployment.'
            }
        }
    }

    post {
        success {
            echo 'Pipeline succeeded!'
        }
        failure {
            echo 'Pipeline failed!'
        }
        always {
            cleanWs()
        }
    }
}

