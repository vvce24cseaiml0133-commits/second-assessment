pipeline {
    agent any

    tools {
        // Configure this exact Maven tool name under Manage Jenkins > Tools.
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
                sh 'mvn -B clean verify'
            }
            post {
                always {
                    junit testResults: '**/target/surefire-reports/*.xml',
                          allowEmptyResults: false
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Running SonarQube analysis'
                withSonarQubeEnv('SonarQube-Local') {
                    sh 'mvn -B sonar:sonar'
                }
            }
        }
    }

    post {
        success {
            echo 'CI pipeline completed: build, tests and SonarQube analysis succeeded.'
        }
        failure {
            echo 'CI pipeline failed. Review the stage logs and Console Output.'
        }
    }
}
