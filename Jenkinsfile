
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading Age Calculator project'
                checkout scm
            }
        }

        stage('Validate Files') {
            steps {
                sh '''
                    test -f index.html
                    test -f style.css
                    test -f index.js
                    test -f Dockerfile

                    echo "All files are available"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t age-calculator:v1 .
                '''
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    docker stop age-calculator || true
                    docker rm age-calculator || true

                    docker run -d \
                        --name age-calculator \
                        --restart unless-stopped \
                        -p 80:80 \
                        age-calculator:v1
                '''
            }
        }

        stage('Verify Website') {
            steps {
                sh '''
                    sleep 5
                    curl -f http://localhost/

                    echo "Website deployed successfully"
                '''
            }
        }
    }

    post {
        success {
            echo 'Age Calculator deployment successful!'
        }

        failure {
            echo 'Age Calculator deployment failed!'
        }
    }
}

