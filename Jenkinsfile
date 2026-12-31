pipeline {
    agent {
        docker {
            image 'registry.local/kaniko-project/executor:debug'
	{
    {

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out!'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application...'

                sh '''
                    mkdir -p dist
                    cp app.js dist/app.js
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application...'

                sh 'test -f dist/app.js'
                sh 'grep -q "express" dist/app.js'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application...'
            }
        }
    }

    post {
        always {
            echo 'Clean up workspace...'
            deleteDir()
        }
    }
}
