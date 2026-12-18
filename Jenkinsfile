pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Build') {
            steps {
                echo 'Tool: Maven'
                echo 'Compile and package the application code'
            }
        }

        stage('Unit and Integration Tests') {
            steps {
                echo 'Tools: JUnit and Mockito'
                echo 'Run unit tests on individual components'
                echo 'Run integration tests on component interactions'
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Tool: SonarQube'
                echo 'Analyse code quality and coding standards'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Tool: Snyk'
                echo 'Scan dependencies for security vulnerabilities'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Tool: AWS CodeDeploy'
                echo 'Deploy application to AWS EC2 staging server'
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo 'Tools: Postman and Newman'
                echo 'Verify application functionality in staging'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'Tool: AWS CodeDeploy'
                echo 'Deploy application to AWS EC2 production server'
            }
        }
    }
}
