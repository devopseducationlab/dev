pipeline {
    agent any

    stages {
        stage('Verify') {
            steps {
                sh 'git --version'
                sh 'pwd'
            }
        }

        stage('Test') {
            steps {
                sh 'test -f Jenkinsfile'
                echo 'Jenkinsfile validation passed'
            }
        }

        stage('Build') {
            steps {
                echo 'Build stage completed successfully'
            }
        }
    }
}
