pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm  // Pulls the latest code from the GitHub repository
            }
        }

        stage('Install Dependencies') {
            steps {
                script {
                    // Install Tavern and other necessary dependencies
                    bat 'pip install -r requirements.txt'  // Use `bat` for Windows systems
                    // OR use PowerShell
                    // powershell 'pip install -r requirements.txt'
                }
            }
        }

        stage('Run Tavern Tests') {
            steps {
                script {
                    // Run Tavern tests using the `auth.tavern.yaml` file
                    bat 'tavern-ci auth.tavern.yaml'  // Use `bat` for Windows systems
                    // OR use PowerShell
                    // powershell 'tavern-ci auth.tavern.yaml'
                }
            }
        }
    }

    post {
        always {
            echo 'Cleaning up after tests...'
        }
        success {
            echo 'Tests completed successfully!'
        }
        failure {
            echo 'Tests failed!'
        }
    }
}
