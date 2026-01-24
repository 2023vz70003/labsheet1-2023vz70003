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
                sh '''
                python --version
                python -m venv venv
                source venv/bin/activate
                python -m ensurepip
                python -m pip install --upgrade pip
                python -m pip install pytest wheel
                pytest
                '''
            }
        }

        stage('Package') {
            steps {
                sh '''
                source venv/bin/activate
                python setup.py bdist_wheel
                '''
            }
        }
    }
}
