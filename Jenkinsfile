pipeline {

    agent any


    tools {

        jdk 'JDK'

        maven 'Maven'

    }


    environment {

        SONARQUBE_SERVER = 'SonarQube'

    }


    stages {


        stage('Pull Code') {

            steps {

                checkout scm

            }

        }



        stage('Maven Build') {

            steps {

                echo 'Building Project'

                bat "mvn clean install"

            }

        }



        stage('SonarQube Analysis') {

            steps {


                withSonarQubeEnv("${env.SONARQUBE_SERVER}") {


                    bat "mvn sonar:sonar"


                }

            }

        }


    }

}