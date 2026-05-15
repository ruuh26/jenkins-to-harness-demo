pipeline {
    agent {
        docker {
            image 'node:18-alpine'
            args '-v /tmp:/tmp'
        }
    }

    environment {
        APP_NAME    = 'my-web-app'
        APP_ENV     = 'production'
        DEPLOY_HOST = credentials('deploy-host-secret')
        API_KEY     = credentials('api-key-secret')
    }

    options {
        timeout(time: 30, unit: 'MINUTES')
        retry(2)
        timestamps()
    }

    stages {
        stage('Install Dependencies') {
            steps {
                echo "Installing dependencies for ${APP_NAME}..."
                sh 'npm ci'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application...'
                sh 'npm run build'
            }
        }

        stage('Test') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        echo 'Running unit tests...'
                        sh 'npm run test:unit'
                    }
                }
                stage('Lint') {
                    steps {
                        echo 'Running linter...'
                        sh 'npm run lint'
                    }
                }
                stage('Security Scan') {
                    steps {
                        echo 'Running security audit...'
                        sh 'npm audit --production'
                    }
                }
            }
        }

        stage('Deploy to Staging') {
            when {
                branch 'develop'
            }
            steps {
                echo 'Deploying to staging environment...'
                sh './scripts/deploy.sh staging'
            }
        }

        stage('Deploy to Production') {
            when {
                branch 'main'
            }
            input {
                message 'Deploy to production?'
                ok 'Yes, deploy it!'
                submitter 'admin,release-team'
            }
            steps {
                echo 'Deploying to production...'
                sh './scripts/deploy.sh production'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded for ${APP_NAME}!"
        }
        failure {
            echo "Pipeline FAILED for ${APP_NAME}. Notifying team..."
        }
        always {
            echo 'Cleaning up workspace...'
            cleanWs()
        }
    }
}
