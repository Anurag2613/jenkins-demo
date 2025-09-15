
// Declarative Pipeline Script for a Demo Project
pipeline {
    agent any // Run on any available agent

    stages {
        stage('Build') {
            steps {
                echo 'Building the application...'
                // sh 'mvn clean install'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                // sh 'mvn test'
            }
        }
        stage('Deploy to Staging') {
            steps {
                echo 'Deploying to Staging...'
                // sh './deploy-staging.sh'
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished.'
        }
        success {
            echo 'Pipeline succeeded! 🎉'
        }
        failure {
            echo 'Pipeline failed! 😟'
        }
    }
}
