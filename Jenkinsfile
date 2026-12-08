
pipeline {
    agent any

    stages {
        stage('Parallel') {
            parallel {
                stage('Task 1') {
                    steps {
                        sh 'sleep 5'
                        echo 'Task 1 completed'
                    }
                }

                stage('Task 2') {
                    steps {
                        catchError(buildResult:'SUCCESS' , stageResult:'FAILURE'){
                        echo 'All tasks completed'
                        sh 'sleep 3'
                        echo 'Task 2 completed'
                        exit 1
                }
                    }
                }

                stage('Task 3') {
                    steps {
                        sh 'date'
                        echo 'Task 3 completed'
                    }
                }
            }
        }

        stage('Final') {
            steps {
                catchError(buildResult:'SUCCESS' , stageResult:'FAILURE'){
                echo 'All tasks completed'
                }
            }
        }
    }
}
