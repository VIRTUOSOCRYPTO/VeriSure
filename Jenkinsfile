
pipeline {
    agent any

    parameters {
        string(
            name: 'USERNAME',
            defaultValue: 'admin',
            description: 'Enter username'
        )

        choice(
            name: 'ENVIRONMENT',
            choices: ['dev', 'test', 'prod'],
            description: 'Select environment'
        )

        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Do you want to run tests?'
        )

        password(
            name: 'DB_PASSWORD',
            defaultValue: '',
            description: 'Enter database password'
        )

        text(
            name: 'MESSAGE',
            defaultValue: 'Welcome to Jenkins',
            description: 'Enter your message'
        )
    }

    stages {
        stage('Display Parameters') {
            steps {
                echo "Username: ${params.USERNAME}"
                echo "Environment: ${params.ENVIRONMENT}"
                echo "Run Tests: ${params.RUN_TESTS}"
                echo "Message: ${params.MESSAGE}"

                echo 'Database password received'
            }
        }

        stage('Testing') {
            when {
                expression {
                    params.RUN_TESTS == true
                }
            }
            steps {
                echo 'Running tests...'
                sh 'sleep 5'
                echo 'Testing completed'
            }
        }

        stage('Deployment') {
            steps {
                echo "Deploying application to ${params.ENVIRONMENT}"
                sh 'sleep 5'
                echo 'Deployment completed'
            }
        }
    }
}
