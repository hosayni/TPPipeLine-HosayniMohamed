pipeline {
    agent {
        docker {
            image 'my-maven-git:latest'
            args '-v /root/.m2:/root/.m2'
        }
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build & Test') {
            steps {
                dir('maven') {
                    sh 'mvn clean test package'
                }
            }
        }
        stage('Run') {
            steps {
                dir('maven') {
                    sh 'java -jar target/maven-1.1.1-SNAPSHOT.jar'
                }
            }
        }
    }
}
