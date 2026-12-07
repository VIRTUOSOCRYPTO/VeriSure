pipeline {
    agent any

    stages {
        stage('st1') {
            steps {
                sh 'sleep 5'
                echo 'hello world'
            }
        }

        stage('st2') {
            steps {
                sh '''
                    #!/bin/bash
                    pwd
                    ls -lrt
                    sleep 10
                '''
            }
        }
    }
}
