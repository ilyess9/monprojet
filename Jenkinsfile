pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Build en cours...'
            }
        }
        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
        stage('Security Scan') {
            steps {
                dependencyCheck additionalArguments: '', odcInstallation: 'OWASP-DC'
            }
        }
    }
}
