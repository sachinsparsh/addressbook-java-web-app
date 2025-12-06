pipeline {
    agent any
    
    tools {
        maven 'maven1'
    }

    stages {
        stage('git-clone') {
            steps {
                git 'https://github.com/stelxin/addressbook-java-web-app.git'
            }
        }
        stage('compile') {
            steps {
                sh 'mvn compile'
            }
        }
        stage('test') {
            steps { 
                sh 'mvn test'
            }
        }
        stage('build') {
            steps {
                sh 'mvn clean package'
            }
        }
    }
}
