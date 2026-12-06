pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "hibaanaya/mon-projet:latest"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/hibaanaya/mon-projet.git'
            }
        }

        stage('Build & Install') {
            steps {
                sh 'python3 -m venv venv'
                sh '. venv/bin/activate && pip install -r requirements.txt'
            }
        }

        stage('Unit Tests') {
            steps {
                sh '. venv/bin/activate && pytest tests/'
            }
        }

        stage('SAST - Bandit') {
            steps {
                sh '. venv/bin/activate && bandit -r src/'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE .'
            }
        }
    }

    post {
        always {
            sh 'rm -rf venv'
        }
        success {
            echo 'Pipeline terminé avec succès.'
        }
        failure {
            echo 'Le pipeline a échoué.'
        }
    }
}
