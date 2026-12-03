pipeline {
    agent any

    environment {
        DOCKER_USER = "marambousteni"
        IMAGE_NAME  = "backend-app"
        IMAGE_TAG   = "latest"
        FULL_IMAGE  = "${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}"
    }

    stages {
        stage('Build & Test Maven') {
            steps {
                sh '''
                    sed -i 's/\r$//' mvnw
                    chmod +x mvnw
                    ./mvnw clean package -DskipTests
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                    docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${FULL_IMAGE}
                '''
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'REGISTRY_USER',
                    passwordVariable: 'REGISTRY_PASS'
                )]) {
                    sh '''
                        echo "$REGISTRY_PASS" | docker login -u "$REGISTRY_USER" --password-stdin
                        docker push ${FULL_IMAGE}
                    '''
                }
            }
        }

        stage('Déploiement MySQL') {
            steps {
                sh '''
                    docker network create devops-net || true
                    docker stop mysql || true
                    docker rm -f mysql || true
                    docker run -d \
                      --name mysql \
                      --network devops-net \
                      -e MYSQL_ROOT_PASSWORD=root \
                      -e MYSQL_DATABASE=gestion_projets_db \
                      -p 3307:3306 \
                      mysql:8.0
                    sleep 20
                '''
            }
        }

        stage('Déploiement backend-app') {
            steps {
                sh '''
                    docker stop backend-app || true
                    docker rm -f backend-app || true
                    docker pull ${FULL_IMAGE}
                    docker run -d \
                      --name backend-app \
                      --network devops-net \
                      -p 8085:8080 \
                      -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/gestion_projets_db?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true" \
                      -e SPRING_DATASOURCE_USERNAME=root \
                      -e SPRING_DATASOURCE_PASSWORD=root \
                      ${FULL_IMAGE}
                '''
            }
        }

        stage('Vérification avec logs') {
            steps {
                sh '''
                    sleep 15
                    docker ps
                    docker logs backend-app
                '''
            }
        }
    }
}
