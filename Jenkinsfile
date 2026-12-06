pipeline {
    agent {
        docker { 
            image 'node:18-alpine' 
            // Mounts the docker socket in case your integration tests need to spin up a DB container
            args '-v /var/run/docker.sock:/var/run/docker.sock'
        }
    }
    
    environment {
        // Force Jest to output results in a format Jenkins can read
        JEST_JUNIT_OUTPUT_DIR = "reports"
        JEST_JUNIT_OUTPUT_NAME = "junit.xml"
    }

    stages {
        stage('Checkout Code') {
            steps {
                // Pulls the code from your GitHub repo
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                // npm ci is faster and stricter than npm install, perfect for CI/CD
                sh 'npm ci'
            }
        }

        stage('Run Unit Tests') {
            steps {
                echo 'Running Unit Tests...'
                // Run tests and generate a JUnit report
                sh 'npx jest tests/unit --ci --reporters=default --reporters=jest-junit'
            }
            post {
                always {
                    // Tells Jenkins to read the test results and show them in the UI
                    junit 'reports/junit.xml'
                }
            }
        }

        stage('Run Integration Tests') {
            steps {
                echo 'Running Integration Tests...'
                // If you need a database for integration, you would start it here using docker
                // e.g., sh 'docker run -d -p 27017:27017 mongo'
                sh 'npx jest tests/integration --ci --reporters=default --reporters=jest-junit'
            }
            post {
                always {
                    junit 'reports/junit.xml'
                }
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
        always {
            // Clean up the workspace
            cleanWs()
        }
    }
}