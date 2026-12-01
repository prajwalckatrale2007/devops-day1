
pipeline {
    agent any

    stages {
        stage('Compile') {
            steps {
                bat 'set "JAVA_HOME=C:\\Program Files\\Eclipse Adoptium\\jdk-21.0.13.10002-hotspot" && "C:\\Users\\prajw\\Downloads\\apache-maven-3.10.0-bin\\apache-maven-3.10.0\\bin\\mvn.cmd" compile'
            }
        }

        stage('Test') {
            steps {
                bat 'set "JAVA_HOME=C:\\Program Files\\Eclipse Adoptium\\jdk-21.0.13.10002-hotspot" && "C:\\Users\\prajw\\Downloads\\apache-maven-3.10.0-bin\\apache-maven-3.10.0\\bin\\mvn.cmd" test'
            }
        }

        stage('Package') {
            steps {
                bat 'set "JAVA_HOME=C:\\Program Files\\Eclipse Adoptium\\jdk-21.0.13.10002-hotspot" && "C:\\Users\\prajw\\Downloads\\apache-maven-3.10.0-bin\\apache-maven-3.10.0\\bin\\mvn.cmd" package'
            }
        }
    }

    post {
        success {
            echo 'Maven Pipeline Completed Successfully!'
        }
        failure {
            echo 'Maven Pipeline Failed!'
        }
    }
}
