pipeline {
    agent any

    tools {
        maven 'Maven'  # Default in Jenkins
    }

    environment {
        DOCKER_IMAGE = "hanish-rishen/sample-java-app:${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/hanish-rishen/sample-java-app.git', credentialsId: 'git-creds'
            }
        }
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage('Docker Build') {
            steps {
                sh "docker build -t ${DOCKER_IMAGE} ."
            }
        }
        stage('Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-hub-creds', passwordVariable: 'PASS', usernameVariable: 'USER')]) {
                    sh 'echo $PASS | docker login -u $USER --password-stdin'
                    sh "docker push ${DOCKER_IMAGE}"
                }
            }
        }
        stage('Deploy to K8s') {
            steps {
                withCredentials([
                  string(credentialsId: 'aws-access-key', variable: 'AWS_ACCESS_KEY_ID'),
                  string(credentialsId: 'aws-secret-key', variable: 'AWS_SECRET_ACCESS_KEY')
                ]) {
                  sh '''
                    aws eks update-kubeconfig --name jenkins-eks-hanish --region us-east-1
                    kubectl set image deployment/sample-app-deployment sample-container=${DOCKER_IMAGE}
                  '''
                }
            }
        }
    }
    post {
        always {
            sh 'docker logout'
        }
    }
}
