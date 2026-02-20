pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Fetching code from GitHub...'
                git branch: 'main', url: 'https://github.com/ramyabharathit/Jenkins_practice.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing dependencies (dummy step for practice)'
                sh 'echo Installing packages...'
            }
        }

        stage('Build Project') {
            steps {
                echo 'Building project (no React app, just practice)'
                sh 'echo Build step running...'
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Running tests (practice step)'
                sh 'echo Test step running...'
            }
        }
    }

    post {
        success { echo 'Pipeline succeeded!' }
        failure { echo 'Pipeline failed!' }
        always { echo 'Pipeline finished.' }
    }
}
