pipeline {
    agent any

    environment {
        SONARQUBE = 'sonarqube-server'          // Your SonarQube credential ID name
        DOCKERHUB = 'dockerhub-login'           // Your DockerHub credential ID name
        DOCKER_IMAGE = "soham613/boardgame-app" // Your DockerHub repo
        KUBECONFIG_CRED = 'kubeconfig'          // Kubernetes config credential ID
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
                        sh """
                            ./mvnw clean verify sonar:sonar \
                            -Dsonar.projectKey=boardgame \
                            -Dsonar.projectName=boardgame \
                            -Dsonar.host.url=http://3.110.199.43:9000 \
                            -Dsonar.login=${env.SONARQUBE_TOKEN}
                        """
                    }
                }
            }
        }

        stage('Maven Build') {
            steps {
                sh "./mvnw clean package -DskipTests"
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh """
                        docker build -t ${DOCKER_IMAGE}:latest .
                    """
                }
            }
        }

        stage('Push to DockerHub') {
            steps {
                script {
                    withCredentials([usernamePassword(
                            credentialsId: "${DOCKERHUB}",
                            usernameVariable: 'DOCKER_USER',
                            passwordVariable: 'DOCKER_PASS'
                    )]) {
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
                    withCredentials([file(credentialsId: "${KUBECONFIG_CRED}", variable: 'KUBECONFIG')]) {
                        sh """
                            export KUBECONFIG=$KUBECONFIG
                            kubectl set image deployment/boardgame-deployment boardgame=${DOCKER_IMAGE}:latest -n boardgame
                            kubectl rollout restart deployment boardgame-deployment -n boardgame
                        """
                    }
                }
            }
        }
    }
}
