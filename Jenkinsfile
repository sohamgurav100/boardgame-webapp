pipeline {
    agent any

    environment {
        SONARQUBE = 'sonarqube-server'          // SonarQube server name (Global Tool)
        DOCKERHUB = 'dockerhub-login'           // DockerHub credentials ID
        DOCKER_IMAGE = "soham613/boardgame-app" // DockerHub image name
        KUBECONFIG_CRED = 'kubeconfig'          // Kubeconfig file credential
    }

    stages {

        /* ------------------ CHECKOUT SOURCE CODE ------------------ */
        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/sohamgurav100/boardgame-webapp.git'
            }
        }

        /* ------------------ SONARQUBE ANALYSIS ------------------ */
        stage('SonarQube Analysis') {
            steps {
                script {
                    withSonarQubeEnv("${SONARQUBE}") {
                        withCredentials([string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')]) {
                            sh """
                                chmod +x mvnw
                                ./mvnw clean verify sonar:sonar \
                                -Dsonar.projectKey=boardgame \
                                -Dsonar.projectName=boardgame \
                                -Dsonar.host.url=http://3.110.199.43:9000 \
                                -Dsonar.login=$SONAR_TOKEN
                            """
                        }
                    }
                }
            }
        }

        /* ------------------ MAVEN BUILD ------------------ */
        stage('Maven Build') {
            steps {
                sh """
                    chmod +x mvnw
                    ./mvnw clean package -DskipTests
                """
            }
        }

        /* ------------------ DOCKER BUILD ------------------ */
        stage('Build Docker Image') {
            steps {
                script {
                    sh """
                        docker build -t ${DOCKER_IMAGE}:latest .
                    """
                }
            }
        }

        /* ------------------ PUSH DOCKER IMAGE ------------------ */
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

        /* ------------------ DEPLOY TO KUBERNETES ------------------ */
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
