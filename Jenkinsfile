
pipeline {
    agent any

    stages {
        stage('Task 1') {
            when {
                allOf {
                    branch 'main'
                    expression {
                        return env.APP == 'frontend'
                    }
                }
            }
            steps {
                echo 'Main branch and frontend application'
            }
        }

        stage('Task 2') {
            steps {
                echo 'Task 2 executed'
            }
        }
    }

    environment {
        APP = 'frontend'
    }
}
