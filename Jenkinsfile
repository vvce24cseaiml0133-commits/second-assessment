
pipeline {
    agent any

    tools {
        maven 'Maven-3.10.2'
    }

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Fetching source code from GitHub'
                checkout scm
            }
        }

        stage('Build and Unit Test') {
            steps {
                echo 'Compiling calculator and running JUnit tests'
                bat 'mvn -B clean verify'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Analyzing code quality using SonarQube'

                withSonarQubeEnv('SonarQube-Local') {
                    bat 'mvn -B sonar:sonar'
                }
            }
        }
    }

    post {
        always {
            junit testResults: '**/target/surefire-reports/TEST-*.xml',
                  allowEmptyResults: true
        }

        success {
            echo 'CI pipeline completed successfully!'
        }

        failure {
            echo 'CI pipeline failed. Check Console Output.'
        }
    }
}
