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
                    sh 'pip install -r requirements.txt'  // If you have a `requirements.txt`, otherwise use `pip install tavern`
                }
            }
        }

        stage('Run Tavern Tests') {
            steps {
                script {
                    // Run Tavern tests using the `auth.tavern.yaml` file
                    sh 'tavern-ci auth.tavern.yaml'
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
