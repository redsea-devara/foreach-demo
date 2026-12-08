
pipeline {

    agent any

    tools {
        maven 'Maven-3.9'
    }

    stages {

        stage('Check Maven') {
            steps {
                bat 'mvn -version'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn -B clean package -DskipTests'
            }
        }

        stage('Test') {
            steps {
                echo  "the munit embedded server not found in jenkins"
            }
        }

        stage('Deployment') {
            steps {
                bat 'mvn -B deploy -DmuleDeploy -DskipTests'
            }
        }
    }
}
