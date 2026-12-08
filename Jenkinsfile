
pipeline {
    agent any

    environment {
        APP = 'frontend'
        DB_URL = '192.168.28.24'
        BRANCH = 'main'
        GIT_URL = 'https://github.com/harshaprakash100/ip_app.git'
        CRED_ID = 'github_hp'
    }

    stages {
        stage('Environment Variable') {
            steps {
                script {
                    echo "${env.APP}: ${env.DB_URL}"
                }

                sh "echo ${APP}"
            }
        }

        stage('Checkout') {
            steps {
                git branch: "${env.BRANCH}",
                    credentialsId: "${env.CRED_ID}",
                    url: "${env.GIT_URL}"
            }
        }

        stage('Parallel Tasks') {
            parallel {
                stage('Check Files') {
                    steps {
                        sh 'ls -lrt'
                        echo 'File check completed'
                    }
                }

                stage('Check Directory') {
                    steps {
                        sh 'pwd'
                        echo 'Directory check completed'
                    }
                }

                stage('System Information') {
                    steps {
                        sh 'hostname'
                        sh 'date'
                        echo 'System check completed'
                    }
                }
            }
        }
    }
}
