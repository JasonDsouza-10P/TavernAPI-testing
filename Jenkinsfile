pipeline {
    agent any

    environment {
        VENV = 'venv'  // Define the virtual environment path
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm  // Pulls the latest code from the GitHub repository
            }
        }

        stage('Set Up Python Environment') {
            steps {
                script {
                    // Create a virtual environment in the 'venv' directory
                    bat 'python -m venv %VENV%'
                    // Ensure pip is up-to-date
                    bat '%VENV%\\Scripts\\pip install --upgrade pip'
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                script {
                    // Install dependencies from requirements.txt
                    bat '%VENV%\\Scripts\\pip install -r requirements.txt'
                }
            }
        }

        stage('Run Tavern Tests') {
            steps {
                script {
                    // Run the Tavern tests using the 'auth.tavern.yaml' file
                    bat '%VENV%\\Scripts\\python -m tavern.cli auth.tavern.yaml'
                }
            }
        }
    }

    post {
        always {
            echo 'Cleaning up after tests...'
            // Clean up by removing the virtual environment
            bat 'rmdir /S /Q %VENV%'
        }
        success {
            echo 'Tests completed successfully!'
        }
        failure {
            echo 'Tests failed!'
        }
    }
}
