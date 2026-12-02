pipeline {
    agent any
    triggers {
        githubPush()
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Jenkinsfile Retrieved from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Application Build Started'
            }
        }

        stage('Testing') {
            steps {
                echo 'Application Testing Completed'
            }
        }
    }
}
