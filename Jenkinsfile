
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/thulasi113/student-results-cicd-exp6.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '"C:\\Users\\hp\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m pip install pytest'
            }
        }

        stage('Unit Testing') {
            steps {
                bat '"C:\\Users\\hp\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m pytest result_calculator.py -v'
            }
        }
    }

    post {
        success {
            echo 'All unit tests passed successfully!'
        }

        failure {
            echo 'Unit testing failed. Please fix the errors.'
        }
    }
}
