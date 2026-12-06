pipeline {
    agent any // Uses your local Windows machine, no Docker needed

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                // Windows uses 'bat' instead of 'sh'
                bat 'npm install'
            }
        }

        stage('Run Unit Tests') {
            steps {
                echo 'Running Unit Tests...'
                bat 'npx jest tests/unit --ci --reporters=default'
            }
        }

        stage('Run Integration Tests') {
            steps {
                echo 'Running Integration Tests...'
                bat 'npx jest tests/integration --ci --reporters=default'
            }
        }
    }
    
    post {
        success {
            echo '✅ Pipeline Succeeded: All tests passed!'
        }
        failure {
            echo '❌ Pipeline Failed: Check the test reports.'
        }
    }
}