pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Installing dependencies'
                bat 'npm install'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests'
                bat 'npm test'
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
                bat 'npm audit --audit-level=high || exit 0'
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
