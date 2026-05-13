# Jenkins Slack Notification Project

This project contains a Jenkins CI/CD pipeline with Slack notification.

## Tools Used

- Jenkins
- GitHub
- Maven
- Slack
- Jenkins Slack Notification Plugin

## Pipeline Stages

1. Checkout code from GitHub
2. Build application using Maven
3. Run tests
4. Send Slack notification on success
5. Send Slack notification on failure

## Jenkinsfile

The pipeline script is available in the `Jenkinsfile`.

## Slack Channel

Slack notification will be sent to:

#jenkins-alerts
