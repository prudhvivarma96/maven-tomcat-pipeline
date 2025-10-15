pipeline {
    agent any

    tools {
        jdk 'Java-17'
        maven 'Maven-3.9.4'
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/prudhvivarma96/demoapp.git'
            }
        }

        stage('Build with Maven') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                deploy adapters: [tomcat9(credentialsId: 'tomcat-creds', path: '', url: 'http://13.233.86.139:8080')],
                    contextPath: 'demoapp',
                    war: '**/target/*.war'
            }
        }
    }
}

