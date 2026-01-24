pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh 'pytest'
            }
        }

        stage('Package') {
            steps {
                sh '''
                python setup.py bdist_wheel
                '''
            }
        }
    }
}
