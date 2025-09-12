pipeline {
    agent any

    environment {
        // Define the Python virtual environment directory
        VENV = 'venv'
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
                    // Create a virtual environment for isolated dependencies
                    bat 'python -m venv $VENV'
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                script {
                    // Install dependencies inside the virtual environment
                    bat """
                    $VENV\\Scripts\\pip install --upgrade pip
                    $VENV\\Scripts\\pip install -r requirements.txt
                    """
                }
            }
        }

        stage('Run Tavern Tests') {
            steps {
                script {
                    // Run Tavern tests using the `auth.tavern.yaml` file
                    bat """
                    $VENV\\Scripts\\python -m tavern.cli auth.tavern.yaml
                    """
                }
            }
        }
    }

    post {
        always {
            // Clean up after tests, removing the virtual environment
            script {
                bat 'rmdir /S /Q $VENV'
            }
        }
        success {
            echo 'Tests completed successfully!'
        }
        failure {
            echo 'Tests failed!'
        }
    }
}
