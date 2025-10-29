pipeline {
    agent any  // Run on any available agent

    stages {
        stage('1. Checkout') {
            steps {
                // DO NOT add a 'git' or 'checkout' command here.
                // The code is already checked out automatically by the Multibranch job.
                echo 'Code was automatically checked out.'
            }
        }
        stage('2. Build') {
            steps {
                echo 'Building the project...'
                // Example: sh 'mvn clean install'
            }
        }
        stage('3. Test') {
            steps {
                echo 'Running tests...'
                // Example: sh 'mvn test'
            }
        }
        stage('4. Deploy to Prod') {
            // This stage ONLY runs on the 'main' branch.
            // This is part of your "branch building strategy".
            when {
                branch 'main'
            }
            steps {
                echo 'Deploying to Production...'
            }
        }
    }
}
