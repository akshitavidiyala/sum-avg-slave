pipeline {
    agent { label 'sum-slave' }  // this will be the label of your Jenkins slave node

    stages {
        stage('Checkout') {
            steps {
                // Get code from GitHub (configured in Jenkins job as SCM)
                checkout scm
            }
        }

        stage('Run in Docker Container') {
            steps {
                script {
                    echo "Running sum_avg.py inside Docker container on slave node..."

                    docker.image('python:3.12-slim').inside {
                        sh 'python sum_avg.py'
                    }
                }
            }
        }
    }
}

