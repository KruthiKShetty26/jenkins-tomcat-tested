pipeline {
    agent any
    
    tools {
        maven 'mymaven' 
    }

    stages {
        stage('Build & Test') {
            steps {
                sh 'mvn clean package'
                // Verification step to see if the file is there
                sh 'ls -l target/' 
            }
        }
        stage('Docker Build') {
            steps {
                // We add a tiny delay just to be safe for the filesystem
                sh 'sleep 5'
                sh 'docker build -t sample-webapp .'
            }
        }
        stage('Deploy') {
            steps {
                sh 'docker stop sample-webapp-container || true'
                sh 'docker rm sample-webapp-container || true'
                sh 'docker run -d -p 8087:8080 --name sample-webapp-container sample-webapp'
            }
        }
    }
}