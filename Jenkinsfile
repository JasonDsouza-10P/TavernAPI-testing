pipeline {
    agent any

    environment {
        VENV = 'venv'  // Define the virtual environment name (this will be the folder name)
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
                    bat 'python -m venv %VENV%'  // Use the %VENV% variable here for Windows path
                    // Ensure pip is up-to-date
                    bat '%VENV%\\Scripts\\pip install --upgrade pip'  // Use Windows path separator '\\'
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                script {
                    // Install dependencies from requirements.txt
                    bat '%VENV%\\Scripts\\pip install -r requirements.txt'  // Use the virtual environment's pip
                }
            }
        }

        stage('Run Tavern Tests') {
            steps {
                script {
                    // Run Tavern tests using the 'auth.tavern.yaml' file
                    bat '%VENV%\\Scripts\\python -m tavern.cli auth.tavern.yaml'  // Use the virtual environment's Python
                }
            }
        }
    }

    post {
        always {
            echo 'Cleaning up after tests...'
            // Clean up by removing the virtual environment
            bat 'rmdir /S /Q %VENV%'  // Use Windows command to remove the virtual environment folder
        }
        success {
            echo 'Tests completed successfully!'
        }
        failure {
            echo 'Tests failed!'
        }
    }
}
