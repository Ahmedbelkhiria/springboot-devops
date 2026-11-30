
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'ahmedblkh/springboot-devops'
    }

    stages {

        stage('1 - Checkout') {
            steps {
                checkout scm
            }
        }

        stage('2 - Build Spring Boot') {
            steps {
                sh '''
                    chmod +x mvnw
                    ./mvnw -B clean package -DskipTests
                '''
            }
        }

        stage('3 - Tests') {
            steps {
                sh '''
                    docker rm -f mysql-ci || true

                    docker run -d \
                      --name mysql-ci \
                      -e MYSQL_ALLOW_EMPTY_PASSWORD=yes \
                      -e MYSQL_DATABASE=test_db \
                      -p 3307:3306 \
                      mysql:8.4

                    for i in $(seq 1 60); do
                      if docker exec mysql-ci mysqladmin ping \
                        -h 127.0.0.1 -uroot --silent; then
                        break
                      fi
                      sleep 2
                    done

                    docker exec mysql-ci mysqladmin ping \
                      -h 127.0.0.1 -uroot --silent

                    SPRING_DATASOURCE_URL='jdbc:mysql://127.0.0.1:3307/test_db?createDatabaseIfNotExist=true' \
                    SPRING_DATASOURCE_USERNAME=root \
                    SPRING_DATASOURCE_PASSWORD= \
                    ./mvnw -B test
                '''
            }
        }

        stage('4 - Docker Build') {
            steps {
                sh '''
                    docker build \
                      -t ${IMAGE_NAME}:${BUILD_NUMBER} \
                      -t ${IMAGE_NAME}:latest .
                '''
            }
        }

        stage('5 - Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login \
                          -u "$DOCKER_USER" --password-stdin

                        docker push ${IMAGE_NAME}:${BUILD_NUMBER}
                        docker push ${IMAGE_NAME}:latest

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker rm -f mysql-ci || true'
        }
    }
}
