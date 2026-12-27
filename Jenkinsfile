pipeline {

    agent any

    parameters {

        choice(
            name: 'ACTION',
            choices: ['DEPLOY', 'ROLLBACK'],
            description: 'Select deployment or rollback'
        )

        choice(
            name: 'VERSION',
            choices: ['v1', 'v2', 'v3'],
            description: 'Select website version'
        )
    }

    stages {

        stage('GitHub Checkout') {

            when {
                expression {
                    params.ACTION == 'DEPLOY'
                }
            }

            steps {

                checkout scm
            }
        }

        stage('Docker Build') {

            when {
                expression {
                    params.ACTION == 'DEPLOY'
                }
            }

            steps {

                sh '''
                docker build -t docker-html:${VERSION} .
                '''
            }
        }

        stage('Deploy Website') {

            steps {

                sh '''
                docker image inspect docker-html:${VERSION}

                docker rm -f docker-html-container || true

                docker run -d \
                --name docker-html-container \
                -p 8090:80 \
                docker-html:${VERSION}
                '''
            }
        }

        stage('Check Deployment') {

            steps {

                sh '''
                docker ps

                curl --fail http://localhost:8090
                '''
            }
        }
    }

    post {

        success {

            echo "Successfully deployed ${params.VERSION}"
        }

        failure {

            echo "Deployment failed"
        }
    }
}
