pipeline {
    agent any

    environment {
        IMAGE_NAME = "yourdockerhubusername/gui-algorithm-calculator"
        TAG = "latest"
    }

    tools {
        maven 'Maven'   // Configure in Jenkins Global Tools
        jdk 'JDK17'
    }

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/muthyalavinuthna/GUI-based-Algorithm-Calculator.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$TAG .'
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh 'echo $PASS | docker login -u $USER --password-stdin'
                }
            }
        }

        stage('Docker Push') {
            steps {
                sh 'docker push $IMAGE_NAME:$TAG'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f k8s/deployment.yml'
                sh 'kubectl apply -f k8s/service.yml'
            }
        }
    }
}
