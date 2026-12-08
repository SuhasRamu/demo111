pipeline {
    agent any

    tools {
        nodejs 'NodeJS-20'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm ci'
            }
        }

        stage('Run Newman Tests') {
            steps {
                bat '''
                    npx newman run Healthcare-API.postman_collection.json ^
                    -e Healthcare.postman_environment.json ^
                    -r cli,htmlextra ^
                    --reporter-htmlextra-export healthcare-api-report.html
                '''
            }
        }

        stage('Verify HTML Report') {
            steps {
                bat 'if exist healthcare-api-report.html (echo HTML REPORT FOUND) else (echo HTML REPORT MISSING & exit /b 1)'
            }
        }
    }

    post {
        always {
            publishHTML(target: [
                reportName: 'Healthcare API Test Report',
                reportDir: '.',
                reportFiles: 'healthcare-api-report.html',
                keepAll: true,
                alwaysLinkToLastBuild: true,
                allowMissing: false
            ])

            archiveArtifacts(
                artifacts: 'healthcare-api-report.html',
                allowEmptyArchive: true
            )
        }
    }
}
