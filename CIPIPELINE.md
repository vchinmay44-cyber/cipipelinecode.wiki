Welcome to the cipipelinecode wiki!
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                // Download source code from Git
                git url: 'https://github.com/yourusername/your-maven-project.git',
                    branch: 'main'
            }
        }

        stage('Build') {
            steps {
                // Build Maven project
                sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                // Run test cases
                sh 'mvn test'
            }
        }
    }

    post {
        always {
            // Publish test reports
            junit '**/target/surefire-reports/*.xml'
        }

        success {
            echo 'Build and tests succeeded!'
        }

        failure {
            echo 'Build or tests failed.'
        }
    }
}