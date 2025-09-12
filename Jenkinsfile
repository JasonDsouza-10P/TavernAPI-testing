pipeline {
    agent any
 
    environment {
        // Optional: Path to Python if needed
        PYTHON_HOME = "C:\\Python39"  // change if different
        PATH = "${env.PYTHON_HOME};${env.PATH}"
    }
 
    stages {
        stage('Checkout') {
            steps {
                // Checkout your Git repo
                checkout scm
            }
        }
 
        stage('Setup Python & Tavern') {
            steps {
                // Install dependencies (Tavern, pytest, etc.)
                bat 'pip install --upgrade pip'
                bat 'pip install -r requirements.txt || pip install tavern pytest'
            }
        }
 
        stage('Run Tavern Tests') {
            steps {
                // Run all Tavern test files in your 'tests' folder
                bat 'pytest tests/ --tb=short -q'
            }
        }
    }
 
    post {
        always {
            // Archive test results
            junit 'tests/**/*.xml' // If Tavern outputs JUnit XML
        }
        success {
            echo 'CI/CD pipeline ran successfully!'
        }
        failure {
            echo 'Pipeline failed. Check logs!'
        }
    }
}
