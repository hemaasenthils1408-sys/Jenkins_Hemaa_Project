pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Cloning repository...'
                git url: 'https://github.com/yourusername/Jenkins_Hemaa_Project.git', branch: "${env.BRANCH_NAME}", credentialsId: 'git-credentials'
            }
        }

        stage('Build') {
            when {
                branch 'main'
            }
            steps {
                echo 'Building main branch by Hemaa'
            }
        }

        stage('Test') {
            when {
                branch 'develop'
            }
            steps {
                echo 'Testing develop branch by Hemaa'
            }
        }

        stage('Merge Request') {
            steps {
                echo 'Merge request automation running by Hemaa'
            }
        }
    }
}
