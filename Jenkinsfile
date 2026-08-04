pipeline {
    agent {
        node {
            label "slave"
        }
    }

    tools {
        maven "mymaven"
    }

    stages {

        stage("Code") {
            steps {
                git 'https://github.com/bharathperala/docker-stack-project.git'
            }
        }

        stage("CQA") {
            steps {
                withSonarQubeEnv("mysonar") {
                    sh """
                        mvn clean verify \
                        org.sonarsource.scanner.maven:sonar-maven-plugin:3.9.1.2184:sonar \
                        -Dsonar.projectKey=cqa
                    """
                }
            }
        }

        stage("Build") {
            steps {
                sh "mvn clean install"
                sh "cp -r target docker-app"
            }
        }
        stage("images"){
        steps{
            sh "docker pull bharath0803/project:dbimage-v1"
            sh "docker pull bharath0803/project:appimage-v1"
           }
        }
        stage("deploy"){
            steps{
                sh "docker stack deploy -c compose.yml app"
            }
        }
        
    }
}
