pipeline {
    agent { label 'agent-1' }

    triggers {
        githubPush()
    }

    stages {
        stage('Build') {
            steps {
                echo 'Triggered automatically by GitHub push!'
            }
        }
    }
}
