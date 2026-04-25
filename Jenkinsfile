pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Run Tests') {
            steps {
                // Menjalankan test di dalam environment sementara
                sh 'pip install -r requirements.txt'
                sh 'pytest test_app.py'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    // Membangun image dengan nama 'my-python-app'
                    sh 'docker build -t my-python-app:latest .'
                }
            }
        }
        
        stage('Run Container') {
            steps {
                script {
                    // Menghentikan container lama jika ada, lalu menjalankan yang baru
                    sh 'docker stop my-app-container || true'
                    sh 'docker rm my-app-container || true'
                    sh 'docker run -d -p 5000:5000 --name my-app-container my-python-app:latest'
                }
            }
        }
    }
}
