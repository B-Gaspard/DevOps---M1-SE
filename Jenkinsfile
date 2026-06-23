pipeline {
    agent any

    stages {
        stage('Install Dependencies') {
            steps {
                echo 'Installing...'
                sh 'npm install'
            }
        }
        stage('Run Tests') {
            steps {
                echo 'Executing tests...'
                sh 'npm test'
            }
        }
        stage('Deploy Local App') {
            steps {
                echo 'Deploying application locally on port 5000...'
                sh 'fuser -k 5000/tcp || true' 
                sh 'nohup npm start > app.log 2>&1 &'
            }
        }
    }
}