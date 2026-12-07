
pipeline {
    agent any

    parameters {
        string(
            name: 'NAME',
            defaultValue: 'Yash',
            description: 'Who should I tell hello to'
        )

        booleanParam(
            name: 'SKIP_TEST',
            defaultValue: false,
            description: 'Skip testing'
        )

        choice(
            name: 'SELECT',
            choices: ['test', 'qa', 'staging', 'prod'],
            description: 'Select environment'
        )
    }

    stages {
        stage('st1') {
            steps {
                echo "NAME: ${params.NAME}"
                echo "SKIP_TEST: ${params.SKIP_TEST}"
                echo "CHOICES: ${params.SELECT}"

                echo "All done"
            }
        }
    }
}
