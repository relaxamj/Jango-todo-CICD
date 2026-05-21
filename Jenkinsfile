pipeline {
    agent any

    stages {

        stage('SCM') {
            steps {
                echo 'Cloning GitHub repository...'

                git branch: 'main',
                    credentialsId: 'github',
                    url: 'https://github.com/relaxamj/Jango-todo-CICD.git'
            }
        }

        stage('Maven Build') {
            steps {
                echo 'Building application using Maven...'

                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image...'

                sh 'docker build -t django-todo-app .'
            }
        }

    }
}
