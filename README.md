Special Thanks to **GenieAshwani** for code 👨‍💻

****These Project Builds Maven Project Through Git and Maven****

****Jenkins Pipeline****


pipeline {
    agent any
    stages {
        stage('Clone Repository') {
            steps {
                git branch: 'main', url: 'https://github.com/GenieAshwani/SB-DEMO.git'
                sh "echo clone repo done"
            }
        }
        stage('Maven Build') {
            steps {
                sh "mvn clean install"
                sh "echo Maven Build Success"
            }
        }
    }
}

