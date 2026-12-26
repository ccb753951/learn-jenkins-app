pipeline {
    agent any

    stages {
        stage('Hello from Github') {
            steps {
                echo 'Hello World from my Git repository'
                sh '''
                    hostname
                    whoami
                    date
                '''
            }
        }
    }
}