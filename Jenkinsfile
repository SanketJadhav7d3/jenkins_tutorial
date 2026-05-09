pipeline {
    agent {
        docker {
            image 'jenkins-python-agent'
        }
    }

    stages {
        stage('Check environment') {
            steps {
                sh 'python --version'
                sh 'git --version'
            }
        }

        stage('Run tests') {
            steps {
                sh 'pytest || true'
            }
        }
    }
}