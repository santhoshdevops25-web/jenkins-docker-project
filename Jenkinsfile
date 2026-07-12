pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-project .'
            }
        }

        stage('Remove Old Container') {
            steps {
                sh '''
                docker rm -f devops-container || true
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker run -d \
                --name devops-container \
                -p 80:80 \
                devops-project
                '''
            }
        }

    }
}
