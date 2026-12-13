pipeline {
    agent any
    environment {
        DOCKER_IMAGE = 'hello-world-app'
    }
    parameters {
            choice(name: 'APP_MESSAGE', choices: ['Grupa-A', 'Grupa-B'], description: 'Komunikat aplikacji')
}
    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/Raku17/app-python.git', branch: 'main'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build(env.DOCKER_IMAGE)
                }
            }
        }
        stage('Run Docker Container') {
            steps {
                script {
                    sh "docker rm -f dim-python-demo || true"
                    sh "docker run -d --name dim-python-demo -p 127.0.0.1:5010:5000 -e APP_MESSAGE='${params.APP_MESSAGE}' hello-world-app"
                }
            }
        }
    }
}
