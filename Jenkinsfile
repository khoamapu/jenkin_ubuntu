pipeline {
    agent {
        label 'ubuntu'
    }
    stages {
        stage('Check system') {
            steps {
                sh '''
                    uname -a
                    whoami
                    java -version
                '''
            }
        }
    }
}
