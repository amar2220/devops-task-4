pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'docker build -t devops-app .'
            }
        }
        stage('Run') {
            steps {
                sh 'docker run -d -p 80:80 devops-app'
            }
        }
    }
}
