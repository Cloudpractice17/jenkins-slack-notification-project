pipeline {
    agent any

    environment {
        SLACK_CHANNEL = '#jenkins-alerts'
        APP_NAME = 'AddressBookApp'
    }

    stages {
        stage('Checkout Code') {
            steps {
                echo "Checking out code from GitHub"
                git 'https://github.com/Sonal0409/DevOpsCodeDemo.git'
            }
        }

        stage('Build') {
            steps {
                echo "Building application"
                sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                echo "Running tests"
                sh 'mvn test'
            }
        }
    }

    post {
        success {
            slackSend(
                channel: "${SLACK_CHANNEL}",
                color: 'good',
                message: "SUCCESS: ${APP_NAME} | Job: ${env.JOB_NAME} | Build: #${env.BUILD_NUMBER} | URL: ${env.BUILD_URL}"
            )
        }

        failure {
            slackSend(
                channel: "${SLACK_CHANNEL}",
                color: 'danger',
                message: "FAILED: ${APP_NAME} | Job: ${env.JOB_NAME} | Build: #${env.BUILD_NUMBER} | URL: ${env.BUILD_URL}"
            )
        }

        aborted {
            slackSend(
                channel: "${SLACK_CHANNEL}",
                color: 'warning',
                message: "ABORTED: ${APP_NAME} | Job: ${env.JOB_NAME} | Build: #${env.BUILD_NUMBER} | URL: ${env.BUILD_URL}"
            )
        }
    }
}
