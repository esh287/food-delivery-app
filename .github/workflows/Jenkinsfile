
pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out Food Delivery source code'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Food Delivery Application'

                sh '''
                test -f index.html
                test -f style.css
                test -f script.js

                echo "All application files are available"
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application files'

                sh '''
                grep -q "Food Delivery Application" index.html
                grep -q "Pizza" index.html
                grep -q "Burger" index.html
                grep -q "Pasta" index.html

                echo "All application checks passed"
                '''
            }
        }

        stage('Package') {
            steps {
                echo 'Creating build artifact'

                sh '''
                mkdir -p build

                cp index.html style.css script.js build/

                cd build

                zip -r ../Food-Delivery-App.zip .
                '''
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'Food-Delivery-App.zip',
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Food Delivery Pipeline Completed Successfully!'
        }

        failure {
            echo 'Food Delivery Pipeline Failed!'
        }
    }
}
