pipeline {
    agent any

    environment {
        SONARQUBE = 'sonarqube-server'
        DOCKERHUB = 'dockerhub'
        DOCKER_IMAGE = "soham613/boardgame-app"
        KUBECONFIG_CRED = 'kubeconfig'
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/sohamgurav100/boardgame-webapp.git'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    withSonarQubeEnv("${SONARQUBE}") {
                        withCredentials([
                            string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')
                        ]) {
                            sh """
                                mvn clean verify sonar:sonar \
                                -Dsonar.projectKey=boardgame \
                                -Dsonar.projectName=boardgame \
                                -Dsonar.host.url=http://localhost:9000 \
                                -Dsonar.login=$SONAR_TOKEN
                            """
                        }
                    }
                }
            }
        }

        stage('Maven Build') {
            steps {
                sh "mvn clean package -DskipTests"
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${DOCKER_IMAGE}:latest ."
            }
        }

        stage('Push to DockerHub') {
            steps {
                script {
                    withCredentials([
                        usernamePassword(
                            credentialsId: "${DOCKERHUB}",
                            usernameVariable: 'DOCKER_USER',
                            passwordVariable: 'DOCKER_PASS'
                        )
                    ]) {
                        sh """
                            echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                            docker push ${DOCKER_IMAGE}:latest
                        """
                    }
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                script {
                    withCredentials([
                        file(credentialsId: "${KUBECONFIG_CRED}", variable: 'KUBECONFIG')
                    ]) {
                        sh """
                            export KUBECONFIG=$KUBECONFIG
                            kubectl set image deployment/boardgame-deployment \
                            boardgame=${DOCKER_IMAGE}:latest -n boardgame
                            kubectl rollout restart deployment boardgame-deployment -n boardgame
                        """
                    }
                }
            }
        }
    }
}
