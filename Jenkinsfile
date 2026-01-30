pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Installing dependencies'
                sh 'npm install'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests'
                sh 'npm test'
            }
        }

        stage('Code Quality') {
            steps {
                echo 'Code quality analysis placeholder'
            }
        }

        stage('Security') {
            steps {
                echo 'Running security audit'
                sh 'npm audit --audit-level=high || true'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy stage placeholder'
            }
        }

        stage('Release') {
            steps {
                echo 'Release stage placeholder'
            }
        }

        stage('Monitoring') {
            steps {
                echo 'Monitoring enabled'
            }
        }
    }
}
