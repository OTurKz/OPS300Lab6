pipeline {
    agent {
        label 'kubectl'
    }

    triggers {
        pollSCM('H/10 * * * *')
    }

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout GitHub Repository') {
            steps {
                checkout scm
                sh 'git log -1 --oneline'
            }
        }

        stage('Deploy to MicroK8s') {
            steps {
                sh '''
                    kubectl apply -f deployment.yaml
                    kubectl apply -f service.yaml
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl rollout status deployment/lab6-web --timeout=180s
                    kubectl get deployments
                    kubectl get pods -l app=lab6-web -o wide
                    kubectl get service lab6-web-service
                '''
            }
        }
    }
}
