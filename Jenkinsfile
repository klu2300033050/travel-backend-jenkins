pipeline {
    agent any
    tools {
        jdk 'JDK17'
        maven 'Maven3'
    }

    stages {
        stage('Checkout Code') {
            steps {
                git 'https://github.com/suneethabulla/travel-backend-jenkins.git'
            }
        }

        stage('Build with Maven') {
            steps {
                bat 'mvn clean package -DskipTests'
            }
        }

        stage('Deploy Application') {
            steps {
                echo 'Starting Spring Boot Application...'
                bat 'java -jar target/*.jar'
            }
        }
    }
}
