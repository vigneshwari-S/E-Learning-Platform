
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'nm-elearning:ci-build'
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
    }

    stages {
        stage('Verify Project Access') {
            steps {
                echo 'Verifying project files...'
                sh '''
                    pwd
                    test -f Dockerfile
                    test -f deployment.yml
                    test -f service.yml
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building E-Learning Docker image...'
                sh 'docker build -t ${IMAGE_NAME} .'
            }
        }

        stage('Load Image into Minikube') {
            steps {
                echo 'Loading Docker image into Minikube...'
                sh 'sudo -n -u vigneshwari /usr/local/bin/jenkins-load-elearning-image'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                echo 'Deploying application to Kubernetes...'
                sh '''
                    kubectl --kubeconfig=${KUBECONFIG} set image deployment/elearning-deployment \
                    elearning-container=${IMAGE_NAME}

                    kubectl --kubeconfig=${KUBECONFIG} rollout status deployment/elearning-deployment

                    kubectl --kubeconfig=${KUBECONFIG} get pods
                '''
            }
        }
    }
}

