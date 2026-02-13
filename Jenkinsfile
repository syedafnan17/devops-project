pipeline {
    agent any

    environment {
        DOCKERHUB = credentials('dockerhub-creds')
        IMAGE_NAME = "yourdockerhub/devops-app"
        TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Clone Code') {
            steps {
                git branch: 'main',
                url: 'https://github.com/yourusername/devops-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t $IMAGE_NAME:$TAG ."
            }
        }

        stage('Push Image') {
            steps {
                sh """
                echo $DOCKERHUB_PSW | docker login -u $DOCKERHUB_USR --password-stdin
                docker push $IMAGE_NAME:$TAG
                """
            }
        }

        stage('Deploy using Ansible') {
            steps {
                sh "ansible-playbook -i inventory deploy.yml"
            }
        }
    }
}

