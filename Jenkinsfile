pipeline {
    agent any

    stages {



        stage('Build Docker Images') {
            steps {
                sh 'docker-compose build'
            }
        }

        stage('Run Containers') {
            steps {
                sh 'docker-compose up -d'
            }
        }

        stage('Test Backend') {
            steps {
                sh 'docker exec backend node test.js'
            }
        }
    }
}
