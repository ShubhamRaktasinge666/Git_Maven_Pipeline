Special Thanks to **GenieAshwani** for code 👨‍💻

****These Project Builds Maven Project Through Git and Maven****

****Jenkins Pipeline****


pipeline { <br>
    agent any <br>
    stages { <br>
        stage('Clone Repository') { <br>
            steps { <br>
                git branch: 'main', url: 'https://github.com/GenieAshwani/SB-DEMO.git' <br>
                sh "echo clone repo done" <br>
            } <br>
        } <br>
        stage('Maven Build') { <br>
            steps { <br>
                sh "mvn clean install" <br>
                sh "echo Maven Build Success" <br>
            }
        }
    }
}

