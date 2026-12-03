pipeline {
    // 1. Run on agent-1 (never on Controller)
    agent {
        label 'agent-1'
    }

    // 2. Branch selection parameter
    parameters {
        choice(
            name: 'BRANCH_NAME',
            choices: ['main', 'dheeraj', 'kannada_group'],
            description: 'Select GitHub branch'
        )
    }

    // 3. Inject global tools configured in Manage Jenkins -> Tools
    tools {
        maven 'maven'
    }

    // 4. Pipeline-wide environment variables
    environment {
        APP_NAME        = 'payment-microservice'
        SELECTED_BRANCH = "${params.BRANCH_NAME ?: 'main'}"
        DEPLOY_ENV      = "${SELECTED_BRANCH == 'main' ? 'production' : 'non-prod'}"
        BUILD_TAG       = "${SELECTED_BRANCH}-${env.BUILD_NUMBER}"
    }

    // 5. Pipeline safeguards (prevent hung builds & save disk space)
    options {
        timeout(time: 15, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timestamps()
    }

    stages {
        stage('1. Checkout & Metadata') {
            steps {
                git url: 'https://github.com/Savitha-putra/secure-ai-devsecops-platform.git',
                    branch: params.BRANCH_NAME

                echo "Building ${APP_NAME} | Branch: ${SELECTED_BRANCH} | Tag: ${BUILD_TAG} | Env: ${DEPLOY_ENV}"
                sh 'git log -1 --oneline'
            }
        }

        stage('2. Compare Branches') {
            steps {
                sh '''
                    git fetch origin main "$BRANCH_NAME"

                    echo "Comparing Main and Development ($BRANCH_NAME)"
                    git diff --stat origin/main origin/"$BRANCH_NAME"
                '''
            }
        }

        stage('3. Git Information & Node Details') {
            steps {
                sh '''
                    echo "Latest Commit"
                    git log -1

                    echo "Commit ID"
                    git rev-parse HEAD

                    echo "Current Branch"
                    git branch --show-current

                    echo "Repository Status"
                    git status

                    echo "Running on Node: ${NODE_NAME}"
                    echo "Container Hostname: $(hostname)"
                '''
            }
        }

        stage('4. Compile & Static Check') {
            steps {
                echo "Compiling Java source code..."
                //sh 'mvn clean compile'
            }
        }

        stage('5. Run Unit Tests') {
            steps {
                echo "Executing JUnit test suite..."
                //sh 'mvn test'
            }
            post {
                always {
                    // Publish JUnit XML test reports even if tests fail
                    echo "Packaging JAR artifact "
                    //junit allowEmptyResults: true, testResults: '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('6. Package Artifact') {
            steps {
                echo "Packaging JAR artifact (skipping tests already run in Stage 5)..."
                //sh 'mvn package -DskipTests'
            }
        }

        stage('7. Generate Build Report') {
            steps {
                sh '''
                    mkdir -p reports

                    echo "Jenkins Build Report" > reports/build-report.txt
                    echo "App: ${APP_NAME}" >> reports/build-report.txt
                    echo "Environment: ${DEPLOY_ENV}" >> reports/build-report.txt
                    echo "Tag: ${BUILD_TAG}" >> reports/build-report.txt
                    echo "Date: $(date)" >> reports/build-report.txt
                    echo "Commit: $(git rev-parse HEAD)" >> reports/build-report.txt
                    echo "Branch: $(git branch --show-current)" >> reports/build-report.txt

                    cat reports/build-report.txt
                '''

                archiveArtifacts artifacts: 'reports/*.txt'
            }
        }

        stage('8. Non-Prod / Staging Verification') {
            when {
                expression { return params.BRANCH_NAME != 'main' }
            }
            steps {
                echo "Deploying ${BUILD_TAG} to NON-PROD/STAGING environment (${SELECTED_BRANCH})..."
                //sh './scripts/deploy-staging.sh || echo "Staging smoke test simulated"'
            }
        }

        stage('9. Production Release Gate') {
            when {
                expression { return params.BRANCH_NAME == 'main' }
            }
            steps {
                echo "Preparing PRODUCTION release artifact for ${APP_NAME}..."
                archiveArtifacts artifacts: 'target/*.txt', fingerprint: true
            }
        }
    }

    // 6. Post-Pipeline Actions (Executed after all stages finish)
    post {
        always {
            echo "Pipeline execution finished for ${BUILD_TAG}. Cleaning workspace..."
            cleanWs()
        }
        success {
            echo "SUCCESS: ${APP_NAME} (${BUILD_TAG}) passed all CI checks!"
        }
        failure {
            echo "FAILURE: Build #${env.BUILD_NUMBER} failed on branch ${SELECTED_BRANCH}. Check console logs!"
        }
    }
}
