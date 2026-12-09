
pipeline {
    agent any

    environment {
        APP = 'frontend'
        CURRENT_ENV = 'prod'
        BRANCH = 'main'
    }

    stages {
        stage('CHECKOUT_REPO') {
            steps {
                checkout([$class: 'GitSCM',
                    branches: [[name: "*/${BRANCH}"]],
                    extensions: [],
                    userRemoteConfigs: [[
                        credentialsId: 'github_hp',
                        url: 'https://github.com/VIRTUOSOCRYPTO/VeriSure.git'
                    ]]
                ])
            }
        }

        stage('CHECK_BRANCH') {
            when {
                allOf {
                    branch 'main'
                    expression {
                        env.APP == 'frontend'
                    }
                }
            }
            steps {
                sh '''
                    echo "GIT_BRANCH: $GIT_BRANCH"
                    echo "BRANCH_NAME: $BRANCH_NAME"
                    echo "CURRENT_ENV: $CURRENT_ENV"
                    ls -lrt
                '''
            }
        }
    }
}
