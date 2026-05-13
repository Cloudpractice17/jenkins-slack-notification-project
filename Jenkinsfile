pipeline {
    agent any

    environment {
        SLACK_CHANNEL = '#jenkins-alerts'
        APP_NAME = 'Jenkins Slack Notification Project'
    }

    stages {
        stage('Checkout Code') {
            steps {
                echo "Checking out code from GitHub"
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo "Build started"
                echo "Building ${APP_NAME}"
            }
        }

        stage('Test') {
            steps {
                echo "Running test cases"
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying application"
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
