pipeline {
    agent { label 'sum-slave' }   // runs on your slave node

    stages {
        stage('Checkout') {
            steps {
                // Pull code from your GitHub repo (SCM is configured in Jenkins job)
                checkout scm
            }
        }

        stage('Run in Docker Container') {
            steps {
                echo "Running sum_avg.py inside Docker container on slave node using docker CLI..."

                // Run Python script inside a Docker container
                sh '''
                    docker run --rm \
                      -v "$PWD":/app \
                      -w /app \
                      python:3.12-slim \
                      python sum_avg.py
                '''
            }
        }
    }
}


