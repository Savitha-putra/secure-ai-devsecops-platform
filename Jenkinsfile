pipeline {
    agent any

    triggers {
        githubPush()
    }

    stages {
        stage('Checkout') {
            steps {
                git(
                    url: 'https://github.com/Savitha-putra/secure-ai-devsecops-platform.git',
                    branch: 'main'
                )
            }
        }

        stage('Build') {
            steps {
                echo 'GitHub Push Detected'
                echo 'Starting Application Build'
            }
        }
    }
}
