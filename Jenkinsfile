pipeline {
    agent any

    tools {
        nodejs "node20"
    }

    stages {

        stage('Clone Code') {
            steps {
                git branch: 'main', url: 'https://github.com/Chitraksh09error/mySocials.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }

        stage('SonarQube Scan') {
            steps {
                script {
                    def scannerHome = tool('sonar-scanner')

                    sh """
                    ${scannerHome}/bin/sonar-scanner \
                    -Dsonar.projectKey=socialsapp \
                    -Dsonar.sources=. \
                    -Dsonar.host.url=http://20.42.101.44:9000 \
                    -Dsonar.login=sqp_696c238d6843d3189e1a404399145eea81f718f2
                    """
                }
            }
        }

    }
}
