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

            post {
                success {
                    emailext(
                        to: '$DEFAULT_RECIPIENTS',
                        subject: "SUCCESS - Testing - Build #${env.BUILD_NUMBER}",
                        body: """The Unit and Integration Tests stage completed successfully.
                        Project: ${env.JOB_NAME}
                        Build: ${env.BUILD_NUMBER}
                        The build log is attached.""",
                        attachLog: true
                    )
                }

                failure {
                    emailext(
                        to: '$DEFAULT_RECIPIENTS',
                        subject: "FAILURE - Testing - Build #${env.BUILD_NUMBER}",
                        body: """The Unit and Integration Tests stage failed.
                        Project: ${env.JOB_NAME}
                        Build: ${env.BUILD_NUMBER}
                        The build log is attached.""",
                        attachLog: true
                    )
                }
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
                echo 'Scan application dependencies for vulnerabilities'
            }

            post {
                success {
                    emailext(
                        to: '$DEFAULT_RECIPIENTS',
                        subject: "SUCCESS - Security Scan - Build #${env.BUILD_NUMBER}",
                        body: """The Security Scan stage completed successfully.
                        Project: ${env.JOB_NAME}
                        Build: ${env.BUILD_NUMBER}
                        The build log is attached.""",
                        attachLog: true
                    )
                }

                failure {
                    emailext(
                        to: '$DEFAULT_RECIPIENTS',
                        subject: "FAILURE - Security Scan - Build #${env.BUILD_NUMBER}",
                        body: """The Security Scan stage failed.
                        Project: ${env.JOB_NAME}
                        Build: ${env.BUILD_NUMBER}
                        The build log is attached.""",
                        attachLog: true
                    )
                }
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
