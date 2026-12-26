pipeline {
    agent any

    stages {
        stage('Hello') {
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