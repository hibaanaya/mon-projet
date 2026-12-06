pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "hibaanaya/mon-projet:latest"
    }

    stages {
        stage('Clonage') {
            steps {
                git branch: 'main', url: 'https://github.com/hibaanaya/mon-projet.git'
            }
        }

        stage('Setup') {
            steps {
                sh 'python3 -m venv venv'
                sh 'venv/bin/pip install --upgrade pip'
                sh 'venv/bin/pip install -r requirements.txt'
            }
        }

        stage('Tests unitaires') {
            steps {
                sh 'venv/bin/pytest tests/'
            }
        }

        stage('SAST - Bandit') {
            steps {
                sh 'venv/bin/bandit -r src/ -ll || true'
            }
        }

        stage('Secrets Scan - Gitleaks') {
            steps {
                sh 'gitleaks detect -s . -v || true'
            }
        }

        stage('Docker Build + Scan') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE .'
                sh 'trivy image $DOCKER_IMAGE || true'
            }
        }

        stage('DAST - OWASP ZAP') {
            steps {
                sh 'docker rm -f app-dast || true'
                sh 'docker run -d -p 5000:5000 --name app-dast $DOCKER_IMAGE'
                sh 'sleep 5'
                sh 'docker run -t --network=host owasp/zap2docker-stable zap-baseline.py -t http://localhost:5000 || true'
                sh 'docker stop app-dast && docker rm app-dast'
            }
        }
    }

    post {
        always {
            sh 'rm -rf venv'
        }
        success {
            echo "Pipeline DevSecOps réussi"
        }
        failure {
            echo "Pipeline échoué - faille détectée"
        }
    }
}
